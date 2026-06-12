# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dead-code-filtering.yaml

## Purpose
This YAML ELF test verifies LLDB filters dead-code ranges so symbols and line tables expose live `_start` code but not dead function `f`.

## Important APIs/Data Structures
The object contains executable `.text` at address `0x80`, debug ranges that include both zero-based and loaded ranges, a compile unit for `a.c`, subprogram DIEs for `f` and `_start`, and a debug line table.

## Control Flow
`yaml2obj` builds the ELF, `lldb-test symbols` validates compile-unit/function output, and LLDB checks the line table plus lookups for `_start` and `f`.

## Dependencies
It depends on YAML ELF generation, LLDB symbol and line-table parsing, and FileCheck.

## Integration Points
The test targets SymbolFileDWARF address range filtering, dead-code elimination awareness, line table pruning, and symbol lookup behavior.

## Risks
Incorrect range normalization could expose dead `f` or hide live `_start`. The YAML combines low_pc/ranges and section addresses, so address-base mistakes are plausible.

## Test and Build Signals
Success is a line table for `a.c` at live addresses, one match for `_start`, and no output for `image lookup -n f`.
