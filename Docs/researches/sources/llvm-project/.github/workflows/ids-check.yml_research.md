# Research: sources/llvm-project/.github/workflows/ids-check.yml

## Purpose
Checks LLVM ABI annotations with the external `ids` tool.

## Important APIs/data structures
Manual `workflow_dispatch` workflow with a single `build` job and uploaded `workflow-args` comments artifact.

## Control flow
The job checks out a pinned `compnerd/ids` revision and llvm-project, collects changed files, installs clang-19 dependencies, configures minimal LLVM and ids builds, runs `ids-check-helper.py`, and uploads generated comments.

## Dependencies
Depends on `compnerd/ids`, clang-19/libclang-19, Ninja, CMake, FileCheck, lit, and LLVM git requirements.

## Integration points
Feeds ABI annotation review comments into the same downstream issue-write commenting mechanism used by other PR checks.

## Risks
Pull request trigger is disabled due to disruption; external ids revision and system package availability are important stability risks.

## Test/build signals
Successful ids build and `ids-check-helper.py` output are the signals; uploaded `workflow-args` drives comment verification.
