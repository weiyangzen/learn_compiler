# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-crashing/recursive-inferior/Makefile

## Purpose
Build recipe for recursive inferior-crashing tests with frame pointers omitted.

## Important APIs and Data Structures
Sets `C_SOURCES := main.c`, adds `CFLAGS_EXTRAS := -fomit-frame-pointer`, and includes `Makefile.rules`.

## Control Flow
The harness builds a recursive crashing executable designed to stress unwinding without frame pointers.
The omitted-frame-pointer flag is essential because the recursive test is meant to exercise LLDB's fallback unwind information rather than the easiest frame-chain case.

## Dependencies
Depends on the recursive `main.c` and LLDB test make rules.

## Integration Points
Supports recursive crash and post-crash stepping tests.
It feeds both the regular recursive crash test and step-after-crash scenarios, so the resulting binary must keep debug info while still omitting frame pointers.

## Risks
Changing the frame-pointer flag weakens the intended unwind coverage.

## Test and Build Signals
A valid executable is built and later produces a recursive crash backtrace.
