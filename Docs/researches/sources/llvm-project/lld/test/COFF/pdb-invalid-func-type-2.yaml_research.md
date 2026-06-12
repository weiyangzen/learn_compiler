# Research: sources/llvm-project/lld/test/COFF/pdb-invalid-func-type-2.yaml

## Purpose
Exercises LLD's PDB writer when an `S_GPROC32_ID` procedure symbol refers to an existing CodeView item that is not an `LF_FUNC_ID`. The test preserves the procedure scope while requiring a diagnostic instead of a crash or silent corruption.

## Important APIs/Data Structures
`yaml2obj`, `lld-link -debug`, `-debug:ghash`, `llvm-pdbutil dump -symbols`, CodeView records `S_GPROC32_ID`, `S_GPROC32`, `S_FRAMEPROC`, `S_END`, and type/id indices.

## Control Flow
The YAML object is materialized, linked twice with normal and global-hash debug type handling, and each link's warning stream is checked. The generated PDB is then dumped to verify that the invalid ID was translated into a retained `S_GPROC32` record with a non-translated type index and balanced scope records.

## Dependencies
Depends on the COFF YAML schema, CodeView debug symbol conversion, PDB module symbol streams, and FileCheck warning matching.

## Integration Points
Covers the boundary between object CodeView records and PDB symbol emission, especially the function-id translation path used by type-server and ghash modes.

## Risks
A regression could discard the procedure record, emit mismatched `S_END` scopes, or treat the invalid record as fatal. The warning wording and index formatting are also part of the observable contract.

## Test/Build Signals
Lit runs `yaml2obj`, two `lld-link` invocations, and `llvm-pdbutil`; success is both the expected warning and a stable symbol dump.
