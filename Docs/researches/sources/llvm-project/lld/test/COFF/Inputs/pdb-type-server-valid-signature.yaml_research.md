# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-valid-signature.yaml

## Purpose
This AMD64 COFF YAML fixture references a type-server PDB by a valid signature and age. It contrasts with invalid-path and missing-file fixtures by using `pdb-diff-cl.pdb` with a concrete GUID and age expected to match an available PDB in the test setup.

## Important APIs/Data Structures
The file contains `.debug$S` procedure and line records for `main`, four debug relocations to `main`, and a `.debug$T` `LF_TYPESERVER2` record. The type-server identity is GUID `{A0D2AB8D-FF28-43CB-9BAF-175B77B76414}`, age `18`, and name `pdb-diff-cl.pdb`.

## Control Flow
The object contributes a small `main` function in `.text$mn`. Debug flow binds the function's procedure record and line records to that symbol, then type processing follows the relative PDB name to import external type data.

## Dependencies
The fixture depends on relative type-server path lookup, GUID/age signature checking, AMD64 debug relocations, and CodeView line/checksum parsing for `t.c`.

## Integration Points
It integrates with type-server signature tests that distinguish a valid PDB identity from invalid path or mismatched signature cases. It also exercises handling of a relative PDB name instead of a full Windows path.

## Risks
The age `18` is part of the signature; changing it to `1` would make it resemble the invalid-path fixture but with different expected behavior. If the external PDB is regenerated, both GUID and age must remain synchronized.

## Test/Build Signals
Signals include successful object creation, four `.debug$S` relocations to `main`, recognition of `pdb-diff-cl.pdb` as the type server, and no diagnostic for GUID/age mismatch.
