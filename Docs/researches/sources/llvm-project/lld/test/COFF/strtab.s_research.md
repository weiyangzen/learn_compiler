# Research: sources/llvm-project/lld/test/COFF/strtab.s

## Purpose
Checks COFF executable string-table contents for long section and symbol names, including import thunk names.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -def -implib`, `lld-link -debug:dwarf`, `llvm-readobj --string-table`, `llvm-nm`, import libraries, and COFF long-name string table entries.

## Control Flow
The test creates an import library from a DEF file, links it with an object containing long and short names, then inspects the executable string table and symbol table.

## Dependencies
Depends on import library generation, long symbol-name storage, debug/DWARF section naming, and COFF symbol table output.

## Integration Points
Covers how LLD serializes long names needed by post-link tools and debuggers.

## Risks
Incorrect string-table offsets can make symbol names unreadable or cause short import names and long `__imp_` variants to alias incorrectly.

## Test/Build Signals
FileCheck expects ordered string-table entries and `llvm-nm` symbols including `__imp_function`, `function`, `main`, and long-name symbols.
