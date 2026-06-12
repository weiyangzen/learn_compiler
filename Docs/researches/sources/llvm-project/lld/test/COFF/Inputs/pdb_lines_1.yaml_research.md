# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb_lines_1.yaml

## Purpose
This AMD64 COFF YAML fixture focuses on PDB line table emission with absolute Windows-style source paths. It includes line records for `main` in `pdb_lines_1.c` and for inline or separate function `foo` in `foo.h`.

## Important APIs/Data Structures
The file contains `.debug$S` symbol records for object metadata, `main`, `foo`, line tables, file checksums, string table data, and build info. `.debug$T` records define function ids for `foo`, `main`, and `bar`. Code and unwind sections include `.text$mn`, `.xdata`, and `.pdata`.

## Control Flow
The first debug subsection describes `main` and its line offsets for lines 2-5 of `pdb_lines_1.c`. Code relocations from `main` call `foo` and `bar`. A second debug subsection describes `foo` with line offsets for lines 2-4 of `foo.h`. Separate unwind records exist for `foo` and `main`.

## Dependencies
The fixture depends on CodeView line subsection parsing, AMD64 relocations, and source file checksum propagation. It also relies on external or separately defined `bar` and `foo` symbols being represented in the symbol table.

## Integration Points
It integrates with PDB line-table tests that compare emitted source paths and line ranges. It is especially useful alongside the relative-path variant to ensure path handling does not change line semantics.

## Risks
Line records are offset-sensitive; changing code bytes or section ordering without updating offsets changes the debug mapping. Absolute paths may also be normalized by consumers, so tests need to be explicit about expected path behavior.

## Test/Build Signals
Signals include line records for `c:\src\llvm-project\build\pdb_lines_1.c` and `c:\src\llvm-project\build\foo.h`, checksums `4EB19DCD86C3BA2238A255C718572E7B` and `061EB73ABB642532857A4F1D9CBAC323`, and correct debug relocations for both `main` and `foo`.
