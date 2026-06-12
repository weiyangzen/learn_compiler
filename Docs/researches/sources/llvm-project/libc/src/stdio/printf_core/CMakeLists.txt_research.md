# Research: sources/llvm-project/libc/src/stdio/printf_core/CMakeLists.txt

## Purpose
This CMake file defines the `printf_core` stdio build slice for LLVM libc, registering entrypoint objects and helper libraries for that platform or subsystem.

## Important APIs/Data Structures
- Uses LLVM libc CMake macros such as `add_entrypoint_object`, `add_header_library`, and helper wrapper functions.
- Associates each source file with its public header and dependency target list.
- Encodes platform policy, including fallback behavior, RPC use, syscall use, or printf feature gating.

## Control Flow
CMake evaluates the declarations at configure time to add targets to the build graph. Conditional blocks select feature-specific dependencies or reject unsupported configurations.

## Dependencies
Dependencies include FILE type headers, stdio macro headers, errno support, `__support/File`, `__support/RPC`, OS utility shims, and printf/scanf core targets depending on the slice.

## Integration Points
The top-level stdio build consumes these targets through direct references or alias selection. Public libc entrypoints are linked from the targets declared here.

## Risks
Incorrect target names or dependency lists can cause silent fallback, missing include paths, or unresolved symbols. Feature flags such as modular printf and full-build mode change which targets are valid.

## Test/Build Signals
CMake configure and target build success for the relevant platform are the first signals. Link tests should verify each declared entrypoint resolves to the intended implementation.
