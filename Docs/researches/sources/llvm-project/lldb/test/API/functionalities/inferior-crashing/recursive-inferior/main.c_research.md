# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-crashing/recursive-inferior/main.c

## Purpose
Recursive C program that crashes after nested calls.

## Important APIs and Data Structures
Defines `recursive_function(int)` and `main`; the recursive base case writes through a null pointer at `// Crash here.`.

## Control Flow
`main` calls `recursive_function(0)`, recursion proceeds to depth ten, then the base case crashes for LLDB backtrace and step testing.
The repeated calls create multiple similar frames, which makes the fixture useful for detecting unwind truncation or wrong frame selection.

## Dependencies
Depends only on the C compiler and the local Makefile.

## Integration Points
Provides recursive stack content for `TestRecursiveInferior.py` and step variants.
The tests use the local variable `i`, the null pointer expression, and the marked crash line to verify expression and source behavior after the fault.

## Risks
Changing recursion depth or the marker line changes backtrace and line-number expectations.

## Test and Build Signals
The dependent tests should observe a crash with frames containing `recursive_function` and `main`.
