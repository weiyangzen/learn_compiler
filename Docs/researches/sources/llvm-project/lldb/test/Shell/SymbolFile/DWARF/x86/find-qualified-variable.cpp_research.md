# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/find-qualified-variable.cpp

## Purpose
This test ensures variable lookup honors qualified names and does not return same-basename static data members from other classes.

## Important APIs/data structures
`struct A` and `struct B` both declare static `int foo`, with out-of-class definitions. The queried symbol is `A::foo`.

## Control flow
The file is compiled as a macOS x86-64 object, then `lldb-test symbols --name=A::foo --find=variable` inspects the result.

## Dependencies
It uses `%clangxx`, `lldb-test`, and `FileCheck`.

## Integration points
It targets qualified variable matching, static data member indexing, and DWARF-to-Clang ownership for class variables.

## Risks
LLDB could overmatch `B::foo`, strip qualification during lookup, or fail to find static members represented out of line.

## Test/build signals
The expected output reports `Found 1 variables`, indicating only `A::foo` matched.
