# Research: sources/llvm-project/libc/src/unistd/linux/CMakeLists.txt

## Purpose
Defines the CMake build graph for unistd entrypoints in this directory, mapping public libc targets to headers, source files, and platform implementations.

## Important APIs/Data Structures
CMake APIs used here include `add_entrypoint_object`, `add_header_library`, or `add_object_library`; declared targets include `alarm`, `access`, `chdir`, `chown`, `close`, `dup`, `dup2`, `dup3`, `faccessat`, `fchdir`, `fchown`, `fork`, `fpathconf`, `execv`, `execve`, `fsync`, `ftruncate`, `getcwd`, `gethostname`, `getpagesize`.

## Control Flow
CMake evaluates each target stanza, attaches `SRCS`, `HDRS`, `DEPENDS`, and compile options where present, and exposes those targets to higher-level libc build files.

## Dependencies
Dependencies are CMake target-level dependencies such as the dependencies attached to each target stanza.

## Integration Points
This file integrates with the LLVM libc build system rather than runtime code; its targets are consumed by aggregate libc entrypoint groups and platform selection logic.

## Risks
The main risk is dependency drift: a missing support dependency can pass textual review but fail when a single entrypoint target is built in isolation.

## Test/Build Signals
Build signals are CMake configure/generate success and the ability to build each declared target independently with its listed dependencies.
