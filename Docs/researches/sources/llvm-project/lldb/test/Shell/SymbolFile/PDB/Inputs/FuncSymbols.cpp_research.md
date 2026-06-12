# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/FuncSymbols.cpp

## Purpose
Supplemental source file for function symbol tests, providing an anonymous-namespace inline function in a separate compiland.

## Important APIs/Data Structures
Defines `InlinedFunction(long)` as `static inline` inside an anonymous namespace.

## Control Flow
The parent test compiles this with the main function-symbol input so PDB records include an internal inline function from another translation unit.

## Dependencies
Depends on the parent PDB build and linker preserving enough inline/debug metadata.

## Integration Points
Supports tests of function symbol enumeration, inlined function handling, anonymous namespace naming, and multi-compiland PDB data.

## Risks
Inline-only functions can disappear or change representation depending on optimization and debug flags.

## Test/Build Signals
No local RUN lines; parent checks inspect generated function symbols.
