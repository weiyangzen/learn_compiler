# Research: sources/llvm-project/lld/test/COFF/symbolizer-inline.s

## Purpose
Tests CodeView inline line table preservation through LLD so `llvm-symbolizer` reports inline call stacks accurately.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -pdb -debug`, `llvm-symbolizer --relative-address`, CodeView `.cv_inline_linetable`, `.cv_loc`, inline site annotations, and PDB line information.

## Control Flow
The assembly encodes modified CodeView inline debug info derived from C++ always-inline functions. After linking, many relative addresses are symbolized and checked for nested inline frames, line changes, file changes, gaps, and unsupported annotation handling.

## Dependencies
Depends on CodeView line-table parsing, PDB line/inlinee stream emission, and symbolizer consumption of linked PDB data.

## Integration Points
Covers the end-to-end pipeline from object CodeView inline records through PDB generation to user-visible stack symbolization.

## Risks
Losing inline-table state produces misleading stack traces, especially across file/line changes or gaps in inline sites.

## Test/Build Signals
FileCheck validates symbolizer output frames for `inlinee_1`, `inlinee_2`, and `main` at selected addresses.
