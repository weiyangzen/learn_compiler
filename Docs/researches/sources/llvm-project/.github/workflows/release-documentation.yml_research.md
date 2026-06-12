# Research: sources/llvm-project/.github/workflows/release-documentation.yml

## Purpose
Builds and uploads release documentation and release notes.

## Important APIs/data structures
Reusable/manual workflow with `release-version` and upload-related inputs; single `release-documentation` job.

## Control flow
It checks out source, sets up Python, installs docs dependencies, builds release docs, uploads release notes as an artifact, clones the www releases repo, and pushes generated documentation when uploading.

## Dependencies
Depends on setup-python, Sphinx requirements, CMake/Ninja docs tooling, checkout, artifacts, and release site credentials.

## Integration points
Publishes documentation assets as part of release orchestration.

## Risks
Upload step depends on external website repo permissions; docs build coverage tracks release-specific paths only.

## Test/build signals
Documentation build success, `release-notes` artifact, and website upload are the signals.
