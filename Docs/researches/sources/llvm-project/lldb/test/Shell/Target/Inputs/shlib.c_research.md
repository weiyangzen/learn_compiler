# Research: sources/llvm-project/lldb/test/Shell/Target/Inputs/shlib.c

## Purpose
Shared-library input that defines the external function used by target tests.

## Important APIs/Data Structures
Defines `exportFunc`, the symbol referenced by `main.c`.

## Control Flow
The parent test builds this as a shared object/library and links or loads it so `main` can call the exported function.

## Dependencies
Depends on parent shared-library build commands and C compiler linkage defaults.

## Integration Points
Provides a simple exported symbol for LLDB target module loading, symbol lookup, and breakpoint tests.

## Risks
Changing the symbol name or visibility breaks the paired `main.c` fixture. Platform default visibility can matter.

## Test/Build Signals
No local RUN lines; parent tests validate library loading and symbol resolution.
