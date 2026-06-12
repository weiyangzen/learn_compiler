# Research: sources/llvm-project/lld/test/COFF/s_udt.s

## Purpose
Checks PDB emission for global and local `S_UDT` records, including forward and complete structure type records.

## Important APIs/Data Structures
`llvm-mc`, `lld-link /DEBUG:FULL`, `/debug:ghash`, `llvm-pdbutil dump -types -globals -symbols -modi=0`, `LF_STRUCTURE`, `LF_POINTER`, `S_UDT`, and `S_GPROC32`.

## Control Flow
The assembly, derived from a C++ source with typedefs and a local type alias, is linked in normal and ghash debug modes. The PDB dump verifies type stream records, global UDT symbols, and the local typedef inside `main` before the function `S_END`.

## Dependencies
Depends on CodeView type merging, global symbol collection, local symbol preservation, and PDB type-index remapping.

## Integration Points
Covers how compiler-emitted typedef/debug type records appear in both TPI and symbol streams after linking.

## Risks
Misplacing local UDT records outside the function scope or remapping forward references incorrectly can confuse debugger type lookup.

## Test/Build Signals
Both link modes must show expected `Struct`, `StructTypedef`, `IntTypedef`, and `main::LocalTypedef` records.
