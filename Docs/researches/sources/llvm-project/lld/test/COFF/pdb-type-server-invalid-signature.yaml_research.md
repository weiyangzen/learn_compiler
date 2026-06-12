# Research: sources/llvm-project/lld/test/COFF/pdb-type-server-invalid-signature.yaml

## Purpose
Tests diagnostics and fallback behavior when an object references a PDB type server whose signature is stale, valid, or reachable only through an alternate path.

## Important APIs/Data Structures
`yaml2obj`, `lld-link -debug`, `-debug:ghash`, `FileCheck`, `LF_TYPESERVER2`, PDB type-server signatures, and LNK4099-style warning text.

## Control Flow
The primary YAML object is linked from the Inputs directory and must warn about a signature mismatch. A companion valid-signature object must not warn, and an invalid-path object must successfully use an adjacent fallback PDB without reporting the missing original path.

## Dependencies
Depends on fixture PDB files under `Inputs`, CodeView type-server loading, native PDB signature validation, and path fallback logic.

## Integration Points
Covers the LLD debug-info ingestion path for `/Zi` objects that reference external type-server PDBs.

## Risks
Overly strict handling would reject otherwise linkable objects; overly permissive handling could merge stale type information into the output PDB.

## Test/Build Signals
Expected warnings for invalid signatures, no warnings for valid signatures, and no invalid-path warning when adjacent fallback succeeds.
