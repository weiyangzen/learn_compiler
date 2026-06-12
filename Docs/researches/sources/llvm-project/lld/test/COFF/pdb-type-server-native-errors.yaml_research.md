# Research: sources/llvm-project/lld/test/COFF/pdb-type-server-native-errors.yaml

## Purpose
Verifies that corrupt native PDB type-server files produce a clear warning without terminating the link.

## Important APIs/Data Structures
`yaml2obj`, `lld-link -debug`, `FileCheck`, native PDB/MSF loading, and type-server diagnostics.

## Control Flow
The YAML object is linked while the working directory exposes a corrupt referenced PDB. FileCheck confirms the warning names the object and reports that the MSF superblock is missing.

## Dependencies
Depends on the Inputs fixture PDB, native PDB reader error propagation, and LLD's debug-info warning formatter.

## Integration Points
Exercises the boundary between LLVM's PDB reader and LLD's type-server recovery path.

## Risks
Low-level PDB parse failures could leak cryptic errors, crash, or be ignored without telling the user that debug info was dropped.

## Test/Build Signals
The warning must include `Cannot use debug info` followed by the corrupt-PDB reason.
