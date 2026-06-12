# Research: sources/llvm-project/lld/test/COFF/Inputs/no-ipi-stream-pdb.pdb.yaml

## Purpose
Minimal PDB YAML containing only a `PdbStream` GUID matching the type-server object fixture. It intentionally lacks an IPI stream.

## Important APIs/Data Structures
Defines `PdbStream.Guid` as `{01234567-0123-0123-0123-0123456789AB}`.

## Control Flow
llvm-pdbutil/yaml2pdb-style tooling materializes a PDB whose identity matches `no-ipi-stream-obj.obj.yaml`; lld then observes missing optional stream content during type-server import.

## Dependencies
Depends on LLVM PDB YAML conversion and lld PDB reader behavior for type-server PDBs.

## Integration Points
Companion PDB for `no-ipi-stream-obj.obj.yaml`.

## Risks
Changing the GUID breaks the identity match. Adding streams may make the test no longer cover missing IPI handling.

## Test/Build Signals
Expected checks verify lld handles the matched PDB without assuming an IPI stream exists.

