# Research: sources/llvm-project/.github/workflows/premerge.yaml

## Purpose
Runs main LLVM premerge CI checks across Linux, Windows, and release-branch macOS.

## Important APIs/data structures
Jobs are `premerge-checks-linux`, `premerge-checks-windows`, and `premerge-check-macos`; concurrency cancels superseded PR runs.

## Control flow
Linux and Windows compute affected projects from changed files and invoke monolithic CI scripts with sccache, uploading artifacts and comment inputs. macOS runs release-branch-focused CMake/Ninja checks.

## Dependencies
Depends on `.ci/compute_projects.py`, `.ci/monolithic-linux.sh`, `.ci/monolithic-windows.sh`, sccache/GCS cache environment, checkout, upload-artifact, and platform toolchains.

## Integration points
Primary CI integration point for compiler/runtimes project checks on PRs and release branches.

## Risks
Project computation controls coverage; cache environment and self-hosted runners are critical external dependencies.

## Test/build signals
Monolithic build/test script success and uploaded premerge artifacts/comments are the signals.
