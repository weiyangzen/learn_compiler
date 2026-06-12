# Research: sources/llvm-project/lldb/test/Shell/Target/Inputs/main.c

## Purpose
Main-program input for LLDB target/shared-library tests.

## Important APIs/Data Structures
Defines `main` that calls external `exportFunc()`.

## Control Flow
The parent test builds this file with `shlib.c` or a shared library, then debugger commands validate target module loading and external symbol resolution.

## Dependencies
Depends on a companion definition of `exportFunc` from `shlib.c` and the parent build/link commands.

## Integration Points
Connects executable-side code to shared-library symbol tests in the LLDB Target shell suite.

## Risks
The function is undeclared in this C file, so compiler warning policy matters. Linkage must match the companion shared library.

## Test/Build Signals
No local RUN lines; parent target tests observe executable/shared-library behavior.
