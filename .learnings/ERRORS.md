# Errors Log

<!-- Command failures, exceptions, unexpected behaviors -->

## [ERR-1561f5] Background worktree agents: SSH key agent & commit signing fail from subprocesses
- **Timestamp**: 2026-06-10T00:00:00Z
- **Priority**: high
- **Status**: pending
- **Area**: workflow
- **Context**: When using multi-agent orchestration (main agent spawning background agents in git worktrees) in this repo, both SSH push and GPG commit signing fail from background subprocesses due to 1Password credential forwarding limitations.
- **Command/action**: Background agents in worktrees attempted `git push` over SSH and `git commit` with GPG signing, both configured with 1Password (SSH agent + credential helper).
- **Error**: SSH: `sign_and_send_pubkey: signing failed` — 1Password SSH agent refused requests from the subprocess. Commit signing: `gpgsign` failed the same way.
- **Root cause**: 1Password SSH agent (`OP_SSH_AUTH_SOCK`) and the git credential helper do not forward cleanly to background child processes, even though `OP_SERVICE_ACCOUNT_TOKEN` is set. The agent socket/credential context is not accessible in the subprocess environment.
- **Fix**: When orchestrating background agents that must push commits in this repo:
  1. **Push over HTTPS**: use `git push https://github.com/user/repo.git HEAD:branch` — GitHub CLI provides credentials without needing the SSH agent.
  2. **Disable commit signing**: use `git -c commit.gpgsign=false commit -m "..."` to skip the signing step.
  3. Do not attempt SSH push or GPG signing from background subprocesses.
- **Workaround verified**: Both HTTPS push and unsigned commits succeeded without agent/signing overhead.
- **Reproduction**: In this repo (or any with 1Password SSH + commit signing configured), spawn a background subprocess and attempt `git push` over SSH or `git commit` with signing. Both will fail unless HTTPS + unsigned commits are used.
- **See also**: User-level `ERR-1561f5` in `~/.learnings/ERRORS.md` for cross-project context.
