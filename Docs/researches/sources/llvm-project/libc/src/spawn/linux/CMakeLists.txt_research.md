# Research: sources/llvm-project/libc/src/spawn/linux/CMakeLists.txt

## Purpose
Defines the Linux-specific posix_spawn entrypoint target.

## Important APIs/Data Structures
Declares add_entrypoint_object(posix_spawn) with linux/posix_spawn.cpp and ../posix_spawn.h.

## Control Flow
CMake maps the Linux source to dependencies on mode_t, fcntl macros, spawn and signal headers, syscalls, cpp::optional, OSUtil, spawn file actions, and signal_utils.

## Dependencies
Depends on libc.hdr.types.mode_t, libc.hdr.fcntl_macros, libc.include.spawn, libc.include.sys_syscall, libc.include.signal, OSUtil, file_actions, and signal_utils.

## Integration Points
The generic spawn/CMakeLists.txt aliases posix_spawn to this OS-specific target.

## Risks
Missing signal_utils would remove the fork-side SigAbortGuard; missing file_actions would break child action interpretation.

## Test/Build Signals
Successful CMake target generation is the build signal; Linux runtime coverage should exercise open/close/dup2 action replay and exec failure behavior.
