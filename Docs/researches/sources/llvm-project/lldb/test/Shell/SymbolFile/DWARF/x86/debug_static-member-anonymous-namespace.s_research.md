# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_static-member-anonymous-namespace.s

## Purpose
This test verifies LLDB lookup and printing for a global object and a static member of a type declared in an anonymous-namespace-like context. It is motivated by producer differences around `DW_AT_external`.

## Important APIs/Data Structures
The file defines data symbol `ug` and handwritten `.debug_info`/`.debug_abbrev` describing type `U`, member `m`, and static member `U::s`. The comments note that some producers omit `DW_AT_external` for such static members.

## Control Flow
`llvm-mc` assembles the object. LLDB runs `target variable ug U::s`, requiring it to print the global `U` instance and then find the qualified static member.

## Dependencies
Depends on `llvm-mc`, LLDB variable lookup, and FileCheck.

## Integration Points
This integrates DWARF type/member parsing, anonymous namespace naming behavior, and target variable lookup for qualified static members.

## Risks
Risks include requiring `DW_AT_external` too strictly, losing the namespace/type context, or resolving only the global object while missing `U::s`.

## Test and Build Signals
Passing output shows `(U) ug = (m = 14159265)` and `(int) U::s = 65295141`.
