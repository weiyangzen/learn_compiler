# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-assert/main.c

## Purpose
C program that intentionally fails an assertion for LLDB inferior-stop tests.

## Important APIs and Data Structures
Defines `hello_world` and `main`, prints the message, and calls `assert(null_ptr)` at the marked line.

## Control Flow
The test launches the program, expects it to stop due to assertion failure, then inspects backtraces, registers, expressions, disassembly, and stepping behavior.
The `hello_world`, `argc`, `argv`, and `null_ptr` values are intentionally simple so expression evaluation after the stop has clear expected output.

## Dependencies
Depends on the C runtime, `stdio.h`, `assert.h`, and the LLDB test Makefile.

## Integration Points
Provides the inferior behavior exercised by `TestInferiorAssert.py`.
The exact source line and global string are part of the test contract because command checks refer to the assertion location and expression results.

## Risks
Optimizing away the assertion or changing the marker comment would break line-number based checks.

## Test and Build Signals
The program builds and stops under LLDB at the assertion site.
