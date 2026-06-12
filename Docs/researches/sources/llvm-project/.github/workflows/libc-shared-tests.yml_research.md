# Research: sources/llvm-project/.github/workflows/libc-shared-tests.yml

## Purpose
Validates LLVM-libc shared-library configurations on MSVC and Linux cross-architecture/compiler combinations.

## Important APIs/data structures
Two jobs: `windows-msvc-shared` and `linux-cross-arch-shared`, both matrix-driven.

## Control flow
Windows checks out sources, configures MSVC, then builds/tests; Linux prepares dependencies and runs separate Clang and GCC configure/build/run flows.

## Dependencies
Depends on checkout, `ilammy/msvc-dev-cmd`, CMake, Ninja, Clang/GCC toolchains, and libc shared build targets.

## Integration points
Exercises shared libc support in toolchain combinations not covered by standard overlay/fullbuild workflows.

## Risks
Cross-architecture setup and dual compiler flows increase maintenance burden and failure modes.

## Test/build signals
CMake configure plus build/run steps for each matrix entry are the signals.
