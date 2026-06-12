# Research: sources/llvm-project/lldb/test/API/functionalities/deleted-executable/main.cpp

## Purpose
This source file is the debuggee fixture for the LLDB API test directory `deleted-executable`. It defines small types, values, and breakpoint locations that let the companion test inspect debugger formatting or runtime behavior.
It has 16 lines and sits beside these listed files: `Makefile, TestDeletedExecutable.py, main.cpp`.

## Important APIs and Data Structures
- Includes: `attach.h`, `chrono`, `fstream`, `thread`
- Functions detected: `main(int argc, char const *argv[])`

## Control Flow
- The debuggee starts at or exposes `main(int argc, char const *argv[])`, with the test stopping at annotated lines or function boundaries.

## Dependencies
- Compile-time includes are `attach.h`, `chrono`, `fstream`, `thread`.

## Integration Points
- Compiled or loaded as the inferior program for the adjacent API test.

## Risks
- Small fixture changes can move breakpoint lines, optimize away locals, or alter type names that formatter assertions depend on.

## Test and Build Signals
- The principal build signal is successful compilation with debug info so LLDB can see the declared locals/types.
