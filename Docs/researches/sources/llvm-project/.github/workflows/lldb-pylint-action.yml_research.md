# Research: sources/llvm-project/.github/workflows/lldb-pylint-action.yml

## Purpose
Runs LLDB Python lint checks on changed files.

## Important APIs/data structures
Single `code_linter` job with concurrency per PR and changed-files filtering.

## Control flow
The job checks out sources, sets up Python, installs dependencies, collects changed LLDB Python files, lists them, and runs the LLDB test-name linter.

## Dependencies
Depends on setup-python, changed-files action, LLDB lint scripts, and Python requirements.

## Integration points
Provides targeted lint feedback for LLDB Python code in PRs.

## Risks
Changed-file filtering can miss generated or renamed paths; lint only covers files selected by the glob set.

## Test/build signals
The linter exit code and uploaded/printed workflow args are the signals.
