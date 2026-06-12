# Research: sources/llvm-project/libc/src/fcntl/linux/CMakeLists.txt

## Purpose
Registers Linux implementations for file-opening and descriptor-control entrypoints.

## Important APIs/Data Structures
- `add_entrypoint_object` blocks define `open`, `openat`, `creat`, and `fcntl` sources, headers, syscall support, errno, and variadic argument dependencies.

## Control Flow
CMake emits Linux-specific entrypoint objects from the platform subdirectory.

## Dependencies
- CMake entrypoints: `creat`, `fcntl`, `open`, `openat`.

## Integration Points
The parent fcntl CMake file aliases or descends into this platform implementation set.

## Risks
- Build risks are missing dependencies, incorrectly scoped aliases, or target-selection conditions that omit an entrypoint in full or overlay builds.

## Test/Build Signals
- Build signal is successful CMake configuration and target generation for every entrypoint named in this file.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
