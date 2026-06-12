# Research: sources/llvm-project/.github/workflows/issue-release-workflow.yml

## Purpose
Allows release backport automation to be driven from issue comments or issue bodies containing `/cherry-pick` commands.

## Important APIs/data structures
Uses `COMMENT_BODY` env and a `backport-commits` job with issue and pull-request write permissions.

## Control flow
For qualifying comments, the job checks out llvm-project with full history, installs GitHub automation requirements, configures llvmbot git identity, and pipes the command body to `github-automation.py release-workflow auto`.

## Dependencies
Depends on `llvm/utils/git/github-automation.py`, release workflow push/create secrets, GitHub issue_comment/issues events, and repository full history.

## Integration points
Connects issue discussion to release branch cherry-pick and PR creation automation.

## Risks
Command parsing is comment-driven; secrets must be tightly scoped because the workflow can push branches and open PRs.

## Test/build signals
Successful branch/PR creation and issue comments from the automation are the operational signals.
