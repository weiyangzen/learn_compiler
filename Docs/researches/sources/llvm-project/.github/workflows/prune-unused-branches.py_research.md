# Research: sources/llvm-project/.github/workflows/prune-unused-branches.py

## Purpose
Identifies stale repository branches, saves patches, and deletes branches not tied to open PRs.

## Important APIs/data structures
Functions include `get_branches`, `query_prs`, `get_branches_from_open_prs`, `get_user_branches_to_remove`, patch generation, deletion, previous-run artifact retrieval, and `main`.

## Control flow
It reads the prior `BranchList` artifact, lists current remote `users/` and `revert-` branches, queries open PRs by head/base, removes branches seen in PRs or not seen last run, writes current branch list, generates patches, and pushes deletions.

## Dependencies
Depends on Git CLI, PyGithub private artifact request APIs, GitHub GraphQL, zip/urllib artifact download, and `GITHUB_TOKEN`.

## Integration points
Companion to `prune-branches.yml`, providing a two-run safety window before deletion.

## Risks
Uses destructive `git push -d`; private API and artifact assumptions can break; race with newly created PRs is logged but possible.

## Test/build signals
Generated `branches.txt`, patch files, and successful delete commands are the signals.
