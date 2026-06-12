# Research: sources/llvm-project/.github/workflows/prune-branches.yml

## Purpose
Runs automation to delete stale `users/` and `revert-` branches after preserving patches.

## Important APIs/data structures
Single `prune-branches` job with contents write permission runs `prune-unused-branches.py` and uploads patch/list artifacts.

## Control flow
The job checks out full branch refs, installs dependencies, creates output directories, runs the script, then uploads `BranchDiffs` and `BranchList` artifacts.

## Dependencies
Depends on PyGithub, Git, checkout fetch settings, `GITHUB_TOKEN`, and the companion Python script.

## Integration points
Keeps repository branch namespace clean while retaining patch artifacts for deleted branches.

## Risks
Deletion is destructive; correctness relies on open-PR detection and previous-run branch list safeguards.

## Test/build signals
Uploaded branch list/patches and logged deletions are the signals.
