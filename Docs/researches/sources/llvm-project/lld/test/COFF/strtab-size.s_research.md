# Research: sources/llvm-project/lld/test/COFF/strtab-size.s

## Purpose
Verifies that the COFF string-table size field is allocated even when the string table payload is otherwise empty.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -debug:dwarf`, `llvm-readobj --file-headers`, COFF symbol table records, and string table size accounting.

## Control Flow
The assembly creates a carefully chosen number of symbols so omitting the four-byte string table size field changes file alignment enough to corrupt symbol-table reporting.

## Dependencies
Depends on COFF symbol-table emission, file alignment, and DWARF debug symbol retention.

## Integration Points
Covers low-level executable writer bookkeeping that external tools such as `llvm-readobj` and dumpbin rely on.

## Risks
If the string-table length field is not reserved, readers may see `SymbolCount: 0` or fail to seek to the symbol table.

## Test/Build Signals
The file header dump must show `SymbolCount: 197`.
