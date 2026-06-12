# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwarf5-atomic.s

## Purpose
This test verifies LLDB's display of DWARF v5 atomic types. It checks both an atomic integer and an atomic struct value.

## Important APIs/Data Structures
The handwritten `.debug_info` and `.debug_abbrev` describe variables `integer` and `structure`, an `_Atomic(int)` type, an `_Atomic(struct_type)` wrapper, and a struct member. Data symbols provide concrete values `14159` and `71828`.

## Control Flow
`llvm-mc` assembles the object. LLDB runs `target variable integer structure`; the type system must preserve the `_Atomic` spelling and still decode the underlying scalar and aggregate values.

## Dependencies
Depends on `llvm-mc`, LLDB's DWARF type parser, and FileCheck.

## Integration Points
This integrates DWARF v5 atomic type tags/attributes with LLDB's compiler type construction and value printing.

## Risks
Risks include stripping atomic qualifiers, treating atomic aggregate types as opaque, or failing to print nested members.

## Test and Build Signals
Passing signals are `(_Atomic(int)) integer = 14159` and `(_Atomic(struct_type)) structure = (member = 71828)`.
