# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-changed/main.c

## Purpose
First inferior-changed C program; it intentionally dereferences a null pointer.

## Important APIs and Data Structures
Defines `main`, prints status text, and dereferences `null_ptr` at the `// Crash here.` marker.

## Control Flow
LLDB launches this version, observes a crash, and records line information before the test rebuilds a non-crashing version.
The crash establishes the baseline behavior that must disappear when the same executable path is rebuilt from `main2.c`.

## Dependencies
Depends on `stdio.h` and the LLDB test Makefile.

## Integration Points
Provides the initial crashing executable for `TestInferiorChanged.py`.
The line-table entry for the `Crash here` marker is used to prove that the first run really came from this source version.

## Risks
Removing the crash or marker comment invalidates the reload test's first phase.

## Test and Build Signals
The dependent test sees exactly one crashed thread and a backtrace mentioning this file and line.
