# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-scopes-a.yaml

## Purpose
This AMD64 COFF YAML fixture models debug scopes for two functions from `a.c`: a small function `g` and a `main` function with nested lexical blocks. It is intended to exercise PDB scope reconstruction, variable placement, and line table merging.

## Important APIs/Data Structures
The fixture uses `.debug$S` symbol subsections with `S_OBJNAME`, `S_COMPILE3`, `S_GPROC32_ID`, `S_FRAMEPROC`, `S_REGREL32`, `S_BLOCK32`, `S_END`, `S_PROC_ID_END`, and `S_BUILDINFO`. The type stream contains procedure, pointer, function id, string id, substring list, and build-info records.

## Control Flow
Debug processing starts with compiler metadata for `a.obj`, then a `g` procedure containing stack-relative variable `x`. A second procedure `main` contains argument `argc`, two nested block records, and scoped locals `x` and `y`. The line table maps `g` to line 1 and `main` to lines 3 through 11 of `a.c`. Relocations tie each procedure, block range, and line range to `g` or `main`.

## Dependencies
The object depends on CodeView symbol stream parsing, AMD64 `SECREL`/`SECTION` relocation handling, and function id type records. It also has `.text$mn`, `.xdata`, and `.pdata` sections for code, unwind, and runtime function metadata.

## Integration Points
The fixture pairs naturally with `pdb-scopes-b.yaml` to validate multiple compilation units with nested scopes. It integrates with the linker's PDB module stream writer, global symbol stream construction, and line-table emission.

## Risks
Scope nesting is fragile: `S_BLOCK32` and `S_END` ordering defines variable lifetime and lexical extent. Relocation counts and offsets must continue matching the encoded debug stream, or block ranges can point at the wrong code.

## Test/Build Signals
Useful signals are successful YAML object generation, eight or more debug relocations resolving across `g` and `main`, stable local names `argc`, `x`, and `y`, and line records that preserve the separate ranges for line 1 and lines 3-11 in `a.c`.
