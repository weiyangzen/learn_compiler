# Research: sources/llvm-project/.github/workflows/version-check.yml

## Purpose
Runs LLVM project version consistency checks.

## Important APIs/data structures
Single `version_check` job checks out sources, installs dependencies, and runs `version-check.py`.

## Control flow
Triggered on relevant pushes and pull requests, it prepares the repository and executes the Python version validation script.

## Dependencies
Depends on checkout, Python dependencies, and the companion version-check script.

## Integration points
Guards release/version metadata consistency in the LLVM project.

## Risks
If trigger filters miss version files, drift could bypass the check; script assumptions about tags determine correctness.

## Test/build signals
The Python script exit code is the build signal.
