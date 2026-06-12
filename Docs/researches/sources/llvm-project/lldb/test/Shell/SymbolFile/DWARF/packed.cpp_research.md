# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/packed.cpp

## Purpose

This C++ LLDB expression test verifies layout reconstruction for packed records, packed-and-aligned records, and derived classes with packed bases. It ensures LLDB's imported DWARF types produce compiler-compatible `alignof` and `sizeof` results.

## Important APIs/Data Structures

The important structures are `packed`, `packed_and_aligned`, `packed_base`, and global `derived : packed, packed_base`. The test commands build with `%clangxx_host -gdwarf` and evaluate `alignof` and `sizeof` for the three aggregate types in LLDB.

## Control Flow

After compilation, LLDB evaluates six expressions and FileCheck compares them to expected layout values: `packed` alignment 1 size 9, `packed_and_aligned` alignment 16 size 16, and `derived` alignment 1 size 13. `main` is empty because the test is entirely type-layout driven.

## Dependencies

It depends on Clang's `packed` and `aligned` attribute DWARF emission, LLDB expression parsing, target ABI layout rules, and FileCheck. Windows is XFAILed because target/compiler behavior differs there.

## Integration Points

This integrates with `DWARFASTParserClang`, Clang AST record layout, and LLDB expression evaluation. It is a user-visible guard for printing and evaluating packed C/C++ data structures from debug info.

## Risks

The main risk is ABI-layout drift in LLDB's type reconstruction. Incorrect packed alignment can break expression evaluation, memory reads, and child-member offsets for real programs. Platform-specific ABI differences make this test sensitive to target triples.

## Test and Build Signals

Passing signals are a successful `%clangxx_host -gdwarf` build and LLDB expression output matching the six checked numeric layout values. The test is expected not to pass on Windows targets.
