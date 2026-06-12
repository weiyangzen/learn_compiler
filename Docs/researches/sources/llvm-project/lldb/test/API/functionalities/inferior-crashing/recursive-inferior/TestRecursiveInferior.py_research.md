# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-crashing/recursive-inferior/TestRecursiveInferior.py

## Purpose
Tests LLDB behavior after a crash inside recursive calls.

## Important APIs and Data Structures
`CrashingRecursiveInferiorTestCase` uses build/run commands, line lookup, breakpoint helpers, crashed-thread helpers, backtrace expectations, register readability checks, Python API checks, and expression evaluation.

## Control Flow
The test launches the recursive program, observes the null-pointer crash in the recursive base case, verifies the backtrace includes recursive frames and `main`, then checks post-crash register/API/expression paths.

## Dependencies
Depends on the recursive Makefile and `main.c` fixture with omitted frame pointers.

## Integration Points
Covers unwinding and debugger usability after a deep recursive crash.

## Risks
Omitted frame pointers make unwinding sensitive to debug info and platform unwind support.

## Test and Build Signals
Passing means LLDB detects one crashed thread and presents a useful recursive backtrace.
