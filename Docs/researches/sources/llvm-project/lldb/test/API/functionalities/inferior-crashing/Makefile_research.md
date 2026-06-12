# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-crashing/Makefile

## Purpose
Build recipe for the basic inferior-crashing tests.

## Important APIs and Data Structures
Sets `C_SOURCES := main.c` and includes shared `Makefile.rules`.

## Control Flow
The LLDB test harness builds the crashing executable before command/API/register/expression crash tests run.
There is no custom rule because the test wants a normal debuggable C program whose only unusual behavior is the deliberate fault.

## Dependencies
Depends on the listed `main.c` and LLDB test-suite make rules.

## Integration Points
Connects inferior-crashing Python tests to their null-deref executable.
The same build artifact is reused by both direct crash tests and step-oriented variants, so changes here affect several behavioral checks.

## Risks
Build flag changes can affect line tables, register readability, and expression behavior after crash.

## Test and Build Signals
A valid executable is produced for `TestInferiorCrashing.py` and step variants.
