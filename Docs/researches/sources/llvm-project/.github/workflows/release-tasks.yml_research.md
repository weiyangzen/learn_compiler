# Research: sources/llvm-project/.github/workflows/release-tasks.yml

## Purpose
Top-level release orchestration workflow triggered by release tag pushes.

## Important APIs/data structures
Jobs validate tag, create GitHub release, call documentation/doxygen/binaries/sources workflows, package/upload lit, and uncomment download links.

## Control flow
After tag validation, it creates a release, builds docs and Doxygen, tests/packages/uploads lit to TestPyPI/PyPI, builds binaries and sources through reusable workflows, then updates website download links.

## Dependencies
Depends on validate-release-version logic, GitHub App token secrets, reusable release workflows, PyPI publish action, and release website scripts.

## Integration points
Main coordinator for LLVM release publication tasks.

## Risks
Many jobs have privileged uploads; tag parsing and release-version propagation must remain exact.

## Test/build signals
Each child workflow result, release creation, PyPI publish, and website update are the signals.
