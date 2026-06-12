# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/no_unique_address-base-alignment.cpp

## Purpose
This XFAIL test documents expected LLDB layout for no-unique-address storage interacting with base classes.

## Important APIs/data structures
The source defines `Empty`, `OverlappingBase`, `Base`, and `OverlappingDerived : Base, OverlappingBase`, then checks the derived type's alignment and size.

## Control flow
It compiles DWARF for Apple x86-64 and runs LLDB expressions `alignof(OverlappingDerived)` and `sizeof(OverlappingDerived)`.

## Dependencies
It uses `%clang`, `%lldb`, and `FileCheck`, and is marked `XFAIL: *`.

## Integration points
It exercises Clang AST record layout import from DWARF, base-class layout, and no-unique-address overlap rules.

## Risks
Base-class and no-unique-address overlap rules are subtle; a wrong model can make LLDB expressions disagree with the compiler ABI layout.

## Test/build signals
The desired output is alignment `4` and size `4` for `OverlappingDerived`.
