# Research: sources/llvm-project/libc/src/dirent/CMakeLists.txt

## Purpose
Registers POSIX directory stream entrypoints.

## Important APIs/Data Structures
- `add_entrypoint_object` blocks cover `opendir`, `readdir`, `closedir`, and `dirfd`, with Linux syscall, allocation, errno, and `DIR` structure dependencies where needed.

## Control Flow
CMake declares each directory API independently so implementations can be selected and linked as entrypoint objects.

## Dependencies
- CMake entrypoints: `opendir`, `dirfd`, `closedir`, `readdir`.

## Integration Points
This build manifest integrates directory wrappers with libc support for file descriptors, memory allocation, and public `dirent` headers.

## Risks
- Build risks are missing dependencies, incorrectly scoped aliases, or target-selection conditions that omit an entrypoint in full or overlay builds.

## Test/Build Signals
- Build signal is successful CMake configuration and target generation for every entrypoint named in this file.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
