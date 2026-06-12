# Research: sources/llvm-project/libc/src/stdio/baremetal/remove.cpp

## Purpose
This file provides a temporary baremetal `remove` implementation that always fails.

## Important APIs/Data Structures
- Exports `LLVM_LIBC_FUNCTION(int, remove, (const char *))`.
- Ignores the path argument.
- Returns `-1` unconditionally.

## Control Flow
There is a single return path with no filesystem interaction and no errno assignment.

## Dependencies
It depends on `remove.h`, common support, and libc configuration macros.

## Integration Points
The top-level stdio CMake file aliases `remove` to the target OS implementation, so this file satisfies that requirement for baremetal builds.

## Risks
Callers receive failure without a specific errno. Any baremetal environment with a filesystem must replace or extend this implementation to support deletion.

## Test/Build Signals
Current tests should verify the stub returns `-1`. Build signals confirm the baremetal target has a `remove` entrypoint even without filesystem support.
