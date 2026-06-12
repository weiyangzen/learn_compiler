# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-crashing/main.c

## Purpose
C program that intentionally segfaults for inferior-crashing tests.

## Important APIs and Data Structures
Defines `hello_world` and `main`, prints status text, and dereferences a null pointer at `// Crash here.`.

## Control Flow
LLDB launches the executable, observes the crash, and then tests backtrace, register, expression, and stepping behavior after the fault.
The global string and `argc`/`argv` parameters give the Python tests stable expression-evaluation targets after the stop.

## Dependencies
Depends on `stdio.h` and the LLDB test Makefile.

## Integration Points
Provides the deterministic fault for `TestInferiorCrashing.py` and `TestInferiorCrashingStep.py`.
The `Crash here` comment anchors source-line lookup, while the null dereference supplies the signal or exception stop reason.

## Risks
Compiler optimization or source edits can alter the fault location and expected stop reason.

## Test and Build Signals
The executable should stop under LLDB with one crashed thread and a line-table reference to this file.
