# Research: sources/llvm-project/libc/src/fcntl/CMakeLists.txt

## Purpose
Selects platform implementations for fcntl-family entrypoints.

## Important APIs/Data Structures
- `add_subdirectory(${LIBC_TARGET_OS})` is the key API, delegating target registration to the OS-specific directory.

## Control Flow
There is no runtime flow; configuration-time control selects the subdirectory based on the libc target OS.

## Dependencies
- CMake entrypoints: `creat`, `fcntl`, `open`, `openat`.
- Subdirectories: `${CMAKE_CURRENT_SOURCE_DIR}/${LIBC_TARGET_OS}`.

## Integration Points
This file integrates public fcntl headers with the Linux implementation manifest in the assigned subset.

## Risks
- Build risks are missing dependencies, incorrectly scoped aliases, or target-selection conditions that omit an entrypoint in full or overlay builds.

## Test/Build Signals
- Build signal is successful CMake configuration and target generation for every entrypoint named in this file.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
