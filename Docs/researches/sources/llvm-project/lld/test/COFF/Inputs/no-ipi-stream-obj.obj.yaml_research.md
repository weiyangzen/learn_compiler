# Research: sources/llvm-project/lld/test/COFF/Inputs/no-ipi-stream-obj.obj.yaml

## Purpose
COFF object with CodeView type-server reference to a PDB that lacks an IPI stream. It tests robustness of PDB/type-server handling.

## Important APIs/Data Structures
Uses I386 COFF, `.debug$T`, `LF_TYPESERVER2` with GUID `{01234567-0123-0123-0123-0123456789AB}`, age `1`, and name `no-ipi-stream-pdb.pdb`.

## Control Flow
lld reads the object's CodeView type server record and attempts to load the referenced PDB. The companion PDB YAML provides only minimal stream data, exercising missing-IPI behavior.

## Dependencies
Depends on CodeView type-server parsing, PDB loading, GUID/age matching, and graceful handling of absent IPI streams.

## Integration Points
Paired with `no-ipi-stream-pdb.pdb.yaml` in PDB tests.

## Risks
GUID, age, and PDB filename must match the companion file. Adding IPI data to the PDB would remove the missing-stream scenario.

## Test/Build Signals
Expected signal is a successful or specifically diagnosed PDB link path without crashes when the IPI stream is absent.

