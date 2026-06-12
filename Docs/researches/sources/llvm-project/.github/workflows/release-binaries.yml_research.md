# Research: sources/llvm-project/.github/workflows/release-binaries.yml

## Purpose
Builds, tests, attests, and optionally uploads one LLVM release binary package.

## Important APIs/data structures
Jobs are `prepare`, `build-release-package`, and `upload-release-binaries`; outputs include release version, ref, package filename, digest, and artifact ID.

## Control flow
Prepare validates permissions and computes package variables. Build checks out source, configures platform-specific release builds, packages binaries, generates digest, uploads artifact, and runs tests. Upload attests and uploads the artifact to the release page.

## Dependencies
Depends on require-release-manager, get-llvm-version, checkout, CMake/Ninja/build scripts, Python setup, artifact upload, and upload-release-artifact.

## Integration points
Core reusable workflow for official release binaries, called directly or via `release-binaries-all.yml`/`release-tasks.yml`.

## Risks
Platform-specific naming and CMake flags are complex; upload path requires strong secret and permission hygiene.

## Test/build signals
Package build, test-release execution, digest generation, artifact upload, attestation, and release upload are the signals.
