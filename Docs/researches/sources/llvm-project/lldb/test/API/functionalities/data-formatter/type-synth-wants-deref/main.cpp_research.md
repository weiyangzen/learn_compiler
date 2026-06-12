# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/type-synth-wants-deref/main.cpp

## Purpose
This source file is the debuggee fixture for the LLDB API test directory `data-formatter/type-synth-wants-deref`. It defines small types, values, and breakpoint locations that let the companion test inspect debugger formatting or runtime behavior.
It has 13 lines and sits beside these listed files: `Makefile, TestTypeSynthRequiresDeref.py, main.cpp, provider.py`.

## Important APIs and Data Structures
- Declared types/aliases: `Wrapper`
- Functions detected: `main()`
- Debugger-visible local/global value names include `x`, `y`

## Control Flow
- The debuggee starts at or exposes `main()`, with the test stopping at annotated lines or function boundaries.

## Dependencies
- The fixture is mostly self-contained and depends on the test Makefile/compiler defaults.

## Integration Points
- Compiled or loaded as the inferior program for the adjacent API test.

## Risks
- Small fixture changes can move breakpoint lines, optimize away locals, or alter type names that formatter assertions depend on.

## Test and Build Signals
- The principal build signal is successful compilation with debug info so LLDB can see the declared locals/types.
