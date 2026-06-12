# Research: sources/llvm-project/lld/test/COFF/pdb-symbol-types.yaml

## Purpose
Checks that symbol type indices are translated correctly from object CodeView type streams into PDB type and ID streams.

## Important APIs/Data Structures
`yaml2obj`, `lld-link -debug`, `llvm-pdbutil dump -symbols -globals`, CodeView `S_PROCREF`, `S_UDT`, `S_GDATA32`, `S_GPROC32`, `S_BUILDINFO`, `LF_FUNC_ID`, and UDT records.

## Control Flow
A YAML encoding of MSVC `/Z7` output is linked into a PDB. FileCheck verifies global records for `main`, `Foo`, `UDT_Foo`, and `global_foo`, then checks the module stream for the translated procedure and build records.

## Dependencies
Relies on CodeView type merging, ID-stream migration, global symbol collection, and PDB symbol formatting.

## Integration Points
Exercises the PDB type-index remapping layer where object-local type indices become final PDB TPI/IPI indices.

## Risks
Off-by-one or wrong-stream translations can make globals reference function IDs as data types or break debugger type display.

## Test/Build Signals
The test passes only when globals and module symbols report the expected final type indices and record order.
