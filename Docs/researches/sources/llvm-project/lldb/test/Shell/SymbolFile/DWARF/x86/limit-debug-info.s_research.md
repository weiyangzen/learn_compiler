# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/limit-debug-info.s

## Purpose
This assembly test checks LLDB expression evaluation when debug information is split across a Windows executable and an added DLL module, with limited debug info present.

## Important APIs/data structures
The file emits PE/COFF DWARF sections that describe `struct A`, member layout, and a variable `var` whose value should print as `(member = 47)`.

## Control flow
The source is assembled twice with `DLL` and `EXE` symbols, linked into a DLL and EXE, then LLDB opens the EXE, adds the DLL module, and evaluates `expression var`.

## Dependencies
It requires `lld`, `llvm-mc`, `lld-link`, `%lldb`, Windows x86-64 COFF support, and `FileCheck`.

## Integration points
It exercises LLDB module addition, expression lookup across modules, COFF DWARF handling, and type completion with limited debug info.

## Risks
The expression evaluator may search only the main executable, fail to complete `A`, or mishandle PE/COFF relocations in hand-authored DWARF.

## Test/build signals
The key expected output is `(lldb) expression var` followed by `(A) $0 = (member = 47)`.
