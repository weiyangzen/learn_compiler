# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/dump_dynamic/main.cpp

## Purpose
This source file is the debuggee fixture for the LLDB API test directory `data-formatter/dump_dynamic`. It defines small types, values, and breakpoint locations that let the companion test inspect debugger formatting or runtime behavior.
It has 26 lines and sits beside these listed files: `TestDumpDynamic.py, main.cpp`.

## Important APIs and Data Structures
- Declared types/aliases: `Base`, `Derived`
- Functions detected: `func()`, `Derived() : Base(), m_derived_data(0x0fedbeef)`, `func()`, `main(int argc, char const *argv[])`
- Debugger-visible local/global value names include `m_derived_data`

## Control Flow
- The debuggee starts at or exposes `func()`, `Derived() : Base(), m_derived_data(0x0fedbeef)`, `func()`, `main(int argc, char const *argv[])`, with the test stopping at annotated lines or function boundaries.
- The fixture includes explicit object/lifetime setup so LLDB can inspect pointers, Objective-C objects, or allocated values while stopped.

## Dependencies
- The fixture is mostly self-contained and depends on the test Makefile/compiler defaults.

## Integration Points
- Compiled or loaded as the inferior program for the adjacent API test.

## Risks
- Small fixture changes can move breakpoint lines, optimize away locals, or alter type names that formatter assertions depend on.

## Test and Build Signals
- The principal build signal is successful compilation with debug info so LLDB can see the declared locals/types.
