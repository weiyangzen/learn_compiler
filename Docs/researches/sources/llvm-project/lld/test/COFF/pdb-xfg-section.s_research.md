# Research: sources/llvm-project/lld/test/COFF/pdb-xfg-section.s

## Purpose
Ensures known XFG CodeView subsections are ignored quietly rather than reported as unknown debug subsections.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -verbose -debug`, XFG `debug$S` subsection kinds `0xFF` and `0x100`, and FileCheck negative matches.

## Control Flow
The object is assembled and linked with verbose debug output. The output stream is checked to ensure no unknown-subsection warning is emitted for XFG hash subsections.

## Dependencies
Uses x86 COFF, CodeView subsection classification, and LLD debug warning policy.

## Integration Points
Documents the current no-support-but-no-warning behavior for XFG metadata in PDB generation.

## Risks
If XFG subsections are treated as arbitrary unknowns, users get noisy warnings for compiler-emitted metadata that LLD intentionally ignores.

## Test/Build Signals
The test passes when both XFG subsection warning strings are absent.
