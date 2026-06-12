# Research: sources/llvm-project/lldb/test/API/functionalities/dead-strip/main.c

## Purpose
This source file is the debuggee fixture for the LLDB API test directory `dead-strip`. It defines small types, values, and breakpoint locations that let the companion test inspect debugger formatting or runtime behavior.
It has 45 lines and sits beside these listed files: `Makefile, TestDeadStrip.py, main.c`.

## Important APIs and Data Structures
- Includes: `stdio.h`
- Functions detected: `f1(char *s)`, `f2(char *s)`, `f3(char *s)`, `main(int argc, const char * argv[])`

## Control Flow
- The debuggee starts at or exposes `f1(char *s)`, `f2(char *s)`, `f3(char *s)`, `main(int argc, const char * argv[])`, with the test stopping at annotated lines or function boundaries.

## Dependencies
- Compile-time includes are `stdio.h`.

## Integration Points
- Compiled or loaded as the inferior program for the adjacent API test.

## Risks
- Small fixture changes can move breakpoint lines, optimize away locals, or alter type names that formatter assertions depend on.

## Test and Build Signals
- The principal build signal is successful compilation with debug info so LLDB can see the declared locals/types.
