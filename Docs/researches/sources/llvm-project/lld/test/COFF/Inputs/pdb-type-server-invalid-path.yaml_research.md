# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-invalid-path.yaml

## Purpose
This AMD64 COFF YAML fixture models a valid object whose type-server path is intentionally invalid. It supports diagnostics for missing or unreadable type-server PDB paths while preserving normal function debug data.

## Important APIs/Data Structures
The fixture includes `.debug$S` procedure records for `main`, line records for `t.c`, file checksum data, and four debug relocations to `main`. The `.debug$T` stream contains `LF_TYPESERVER2` with GUID `{A0D2AB8D-FF28-43CB-9BAF-175B77B76414}`, age `1`, and path `c:\some_invalid_path_AABB98765\pdb-diff-cl.pdb`.

## Control Flow
The object describes `main` in debug records and binds those records to `.text$mn`. During type processing, the linker follows the `LF_TYPESERVER2` path and should fail because the path is deliberately not expected to exist.

## Dependencies
The fixture depends on type-server path handling, PDB lookup diagnostics, and AMD64 debug relocations. It also relies on the object's local debug records being structurally valid so failures isolate to path resolution.

## Integration Points
It integrates with PDB type-server error tests, especially alongside fixtures that use the same GUID with a valid relative path or valid signature. It exercises how LLD reports unavailable external type data.

## Risks
If a test environment accidentally contains the invalid path, the negative condition could be compromised. The fixture also uses a realistic Windows absolute path, so path normalization changes can alter diagnostics.

## Test/Build Signals
Signals include valid COFF YAML conversion, successful relocation of `main` debug ranges, and a failure message or error path associated specifically with `some_invalid_path_AABB98765`.
