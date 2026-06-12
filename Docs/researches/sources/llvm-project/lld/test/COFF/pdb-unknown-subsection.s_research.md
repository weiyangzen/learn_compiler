# Research: sources/llvm-project/lld/test/COFF/pdb-unknown-subsection.s

## Purpose
Checks that an unknown CodeView `debug$S` subsection is ignored with a single warning and does not prevent PDB production.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -debug`, `llvm-pdbutil dump -symbols`, `debug$S` subsection kinds, and `S_COMPILE3`.

## Control Flow
The assembly emits ordinary CodeView compile information plus a synthetic unknown subsection kind `0x1FF`. Linking should warn once, and the PDB symbol dump should still contain the compile record.

## Dependencies
Requires x86 COFF assembly, CodeView debug subsection parsing, warning emission, and PDB module symbol serialization.

## Integration Points
Protects forward compatibility with object files that carry debug subsections newer than LLD understands.

## Risks
Failing the link would reject future compiler output; silently ignoring all unknown data could hide unsupported debug features from users.

## Test/Build Signals
FileCheck enforces exactly one `ignoring unknown debug$S subsection kind 0x1FF` warning and a valid symbols dump.
