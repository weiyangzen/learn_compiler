# Research: sources/llvm-project/.github/workflows/release-doxygen.yml

## Purpose
Builds and uploads release Doxygen documentation after validating release-manager permissions.

## Important APIs/data structures
Jobs are `release-doxygen-validate-input` and `release-doxygen`; inputs include release version and upload controls.

## Control flow
Validation checks release manager access and version format. Build checks out sources, installs dependencies, builds Doxygen output, creates an app token, and uploads generated docs.

## Dependencies
Depends on require-release-manager, validate-release-version, setup-python, Doxygen-related dependencies, app-token secrets, and release upload scripts.

## Integration points
Complements release documentation with generated API/reference pages.

## Risks
Doxygen builds are heavy and sensitive to dependency versions; upload requires release environment secrets.

## Test/build signals
Validation job success, Doxygen build completion, and upload command success are the signals.
