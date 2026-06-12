# Research: sources/llvm-project/lld/test/COFF/pdb-lib.s

## Purpose
Checks that PDB module descriptors correctly identify object files loaded directly and object members loaded from a COFF library.

## Important APIs/Data Structures
`llvm-mc`, `llc`, `llvm-lib`, `lld-link -debug`, `llvm-pdbutil dump -modules`, PDB module and object path fields.

## Control Flow
The test builds `foo.obj`, builds `bar.obj` from an input LLVM IR file, archives `bar.obj` into `bar.lib`, links with debug info, and dumps PDB modules. FileCheck verifies direct objects use absolute paths while the library member module name remains the archive member name.

## Dependencies
Relies on the x86 Windows MSVC target, archive member loading, path canonicalization, and PDB DBI module records.

## Integration Points
Links archive handling to PDB module metadata so debugging tools can map contributions back to both direct objects and library members.

## Risks
Path normalization changes can break reproducibility or debug lookup. Confusing archive path and member path would make module diagnostics misleading.

## Test/Build Signals
The module dump must contain `foo.obj`, `bar.obj`, and `* Linker *` with the expected object-path relationships.
