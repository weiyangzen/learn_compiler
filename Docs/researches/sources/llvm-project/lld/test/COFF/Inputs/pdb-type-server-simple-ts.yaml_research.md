# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-simple-ts.yaml

## Purpose
This YAML file represents the simple valid type-server PDB referenced by the simple `a` and `b` object fixtures. It supplies the real type definitions that object-side `LF_TYPESERVER2` records point to.

## Important APIs/Data Structures
The top-level PDB identity has age `1` and GUID `{41414141-4141-4141-4141-414141414141}`. The `TpiStream` includes `LF_STRUCTURE` records for `Foo`, a field list with member `x`, procedure and function-id records for `main` and `g`, and related pointer/argument-list records.

## Control Flow
There is no executable control flow. A linker or PDB reader matches the type server by GUID and age, then imports type records from the TPI stream to satisfy object-side references to `Foo`, `main`, and `g`.

## Dependencies
The file depends on PDB YAML support and CodeView TPI parsing. It is coupled to the simple object fixtures through the shared GUID, age, and `ts.pdb` path embedded in their type-server records.

## Integration Points
It integrates with LLD's type-server import cache and final PDB type stream construction. It should provide a single authoritative definition of `Foo` for both simple object files.

## Risks
If the GUID or age changes here without changing the objects, type-server lookup fails. If the `Foo` type record layout changes, tests expecting a specific imported type shape may need updates.

## Test/Build Signals
Signals include successful PDB YAML parsing, availability of `Foo` with unique name `.?AUFoo@@`, field member `x`, and matching type-server identity with the simple `a` and `b` objects.
