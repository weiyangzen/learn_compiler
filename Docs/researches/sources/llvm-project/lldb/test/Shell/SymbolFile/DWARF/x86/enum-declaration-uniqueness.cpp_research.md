# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/enum-declaration-uniqueness.cpp

## Purpose
This test ensures LLDB does not create duplicate Clang AST enum declarations when one linked object contributes a forward enum declaration and another contributes the definition.

## Important APIs/data structures
The central type is `enum MyEnum : int` with enumerator `MyEnum_A`, plus global `my_enum` and reference `my_enum_ref`. The AST dump is the key observable structure.

## Control flow
The same source is compiled twice with `FILE_A` and `FILE_B`, linked together, and inspected through `target variable my_enum my_enum_ref` and `image dump ast`.

## Dependencies
It requires `lld`, `%clangxx`, `%lldb`, and `FileCheck` on an x86-64 Linux target.

## Integration points
The test covers LLDB DWARF type uniquing, forward-declaration completion, reference display, and Clang AST import for enum definitions spanning compile units.

## Risks
Duplicate enum declarations can break expression evaluation, create ambiguous type lookup results, or cause variables and references to render through different enum identities.

## Test/build signals
The expected output shows `my_enum = MyEnum_A`, `my_enum_ref` resolving to the same value, one `EnumDecl MyEnum`, one `EnumConstantDecl`, and no second `MyEnum` declaration after the definition.
