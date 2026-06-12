# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-changed/main2.c

## Purpose
Second inferior-changed C program; it replaces the crashing executable with a non-crashing version.

## Important APIs and Data Structures
Defines `main`, allocates an integer with `malloc`, stores `7`, and prints through the valid pointer at the `// Not crash here.` marker.

## Control Flow
After a delay and rebuild, LLDB reruns the target and should reload this new executable instead of using stale crash behavior.

## Dependencies
Depends on `stdio.h`, `stdlib.h`, and the LLDB test Makefile override.

## Integration Points
Provides the second phase of `TestInferiorChanged.py`.

## Risks
If this program crashes or the marker moves, the test cannot distinguish reload failure from source behavior.

## Test and Build Signals
The test passes when no crash is reported and a breakpoint resolves in this file.
