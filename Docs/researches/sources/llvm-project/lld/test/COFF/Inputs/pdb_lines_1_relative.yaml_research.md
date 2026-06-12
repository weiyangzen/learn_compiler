# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb_lines_1_relative.yaml

## Purpose
This AMD64 COFF YAML fixture is the relative-path counterpart to the absolute-path line table input. It tests that PDB generation preserves or correctly interprets line records whose file names are `.\pdb_lines_1.c` and `.\foo.h`.

## Important APIs/Data Structures
The fixture uses `.debug$S` records for compile metadata, `main`, `foo`, line tables, file checksums, string tables, and build info. Type records include procedure and function-id records for `main` and `foo`. The symbol table includes `.file`, `@feat.00`, external `main`, `foo`, and `bar`, and repeated `.text`, `.pdata`, and `.debug$S` sections.

## Control Flow
The first code/debug pair describes `main`, with line offsets for relative source `.\pdb_lines_1.c`. A later code/debug pair describes `foo`, with line offsets for `.\foo.h`. `.text` relocations call `foo` and `bar`, and `.pdata` records describe runtime function ranges for both functions.

## Dependencies
The fixture depends on AMD64 COFF relocation handling, CodeView line table parsing, and path treatment for relative Windows-style names. It also depends on the file checksum records remaining paired with the relative file names.

## Integration Points
It integrates with line-table tests that compare behavior against `pdb_lines_1.yaml`. The linker's module line writer and source file table builder must handle relative paths without losing checksums or merging them incorrectly with absolute paths.

## Risks
Relative paths are susceptible to normalization differences. The fixture intentionally has `Columns: []`, so adding column records could change what line-table tests are actually measuring.

## Test/Build Signals
Signals include successful handling of `.\pdb_lines_1.c` and `.\foo.h`, checksums `9A64DD4298487888B1D99F825D520C5E` and `A9D05E6DC184DE20A57797E24F8B0E97`, debug relocations for `main` and `foo`, and stable external symbols `foo`, `bar`, and `main`.
