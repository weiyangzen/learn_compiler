# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/parallel-indexing-stress.s

## Purpose
This assembly test stress-tests LLDB's parallel indexing of many compile units containing similarly named variables.

## Important APIs/data structures
The macro `generate_unit` emits one data symbol and one DWARF compile unit with variable `A` of type `int`. The file repeats the macro 256 times.

## Control flow
`llvm-mc` assembles the object, then LLDB runs `target variable A`; `FileCheck` verifies all expected instances print.

## Dependencies
It uses `llvm-mc`, `%lldb`, and `FileCheck` for x86-64 ELF DWARF.

## Integration points
It exercises `SymbolFileDWARF` compile-unit indexing, parallel index aggregation, name lookup for repeated globals, and stable result enumeration.

## Risks
Concurrency bugs can drop CUs, race while populating indexes, duplicate entries incorrectly, or produce nondeterministic output ordering/counts.

## Test/build signals
The central signal is `CHECK-COUNT-256: A = 47`, proving all 256 compile units contribute a visible variable.
