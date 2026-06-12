# Research: sources/llvm-project/.github/workflows/libc-overlay-tests.yml

## Purpose
Runs LLVM-libc overlay precommit tests on supported host platforms.

## Important APIs/data structures
Single matrix `build` job with platform-specific dependency preparation and reusable CMake path variables.

## Control flow
After setup and dependency installation, it configures the overlay build, invokes Ninja, and runs overlay tests.

## Dependencies
Depends on ccache-action, platform package managers, CMake, Ninja, and LLVM-libc overlay build targets.

## Integration points
Covers libc overlay integration for pull requests across Linux, Windows, and macOS.

## Risks
Platform-specific dependency steps can diverge; ccache and generator settings must match each runner.

## Test/build signals
Successful configure, build, and test steps are the signals.
