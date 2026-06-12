# Research: sources/llvm-project/libc/src/spawn/CMakeLists.txt

## Purpose
Defines the generic spawn build graph and forwards the posix_spawn entrypoint to the target-OS implementation.

## Important APIs/Data Structures
Declares the file_actions header library, entrypoint objects for file_actions init/destroy/addclose/adddup2/addopen, and an alias for posix_spawn.

## Control Flow
CMake conditionally adds the OS subdirectory, builds the shared file_actions support, then registers each POSIX file-action entrypoint with its source/header dependencies.

## Dependencies
Depends on spawn.h, stdint proxy types, placement new support, errno, and the target OS posix_spawn target.

## Integration Points
This file links generic POSIX spawn file-action management to the Linux posix_spawn implementation.

## Risks
If the alias target or file_actions dependency is wrong, posix_spawn may build without the action list structures it interprets in the child.

## Test/Build Signals
Build validation is target graph resolution: every add_entrypoint_object must resolve the listed source/header pair and .${LIBC_TARGET_OS}.posix_spawn.
