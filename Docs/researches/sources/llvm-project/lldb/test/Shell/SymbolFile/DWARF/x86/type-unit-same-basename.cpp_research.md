# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/type-unit-same-basename.cpp

## Purpose
This test ensures LLDB distinguishes a nested type in a type unit from a non-nested type with the same basename, avoiding past recursion/crash behavior.

## Important APIs/data structures
The source defines `NS::Struct`, `NS::Outer::Struct`, and `struct X : NS::Outer::Struct`, with global constexpr `x`.

## Control flow
Two translation units are compiled with `-fdebug-types-section` and `-flimit-debug-info`, linked with unresolved references allowed, and LLDB prints `target variable x`.

## Dependencies
It requires `lld`, `%clangxx`, `ld.lld`, `%lldb`, and `FileCheck`.

## Integration points
It covers DWARF type-unit lookup, basename disambiguation, nested type ownership, and variable display for inherited nested records.

## Risks
If LLDB keys only on basename, it may believe `NS::Outer::Struct` is the same as `NS::Struct`, causing incorrect layout or recursive completion.

## Test/build signals
Expected output shows `x` as `const X`, containing `NS::Outer::Struct` with fields `x = 42`, nested `o = (x = 47)`, and `y = 24`.
