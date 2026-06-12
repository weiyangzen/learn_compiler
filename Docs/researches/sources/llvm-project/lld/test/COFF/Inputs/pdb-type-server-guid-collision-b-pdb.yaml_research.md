# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-guid-collision-b-pdb.yaml

## Purpose
This YAML file represents the `b` side PDB type-server stream in a GUID collision scenario. It shares GUID `{FFFFFFFF-FFFF-FFFF-FFFF-FFFFFFFFFFFF}` and age `1` with the `a` PDB, but its user type is `Bar` rather than `Foo`.

## Important APIs/Data Structures
The main data structure is `TpiStream`. It contains `Bar`, field list/member information for `Bar::x`, and a set of MSVC attribute type records similar to the `a` PDB. The identity fields `Age` and `Guid` are the critical matching inputs.

## Control Flow
The PDB consumer reads the type server identity and then imports TPI records on demand. Object-side UDT references to `Bar` should resolve to this stream's `Bar` records, not to the colliding `Foo` stream from the `a` PDB.

## Dependencies
This file depends on PDB YAML parsing and CodeView TPI record support. It is coupled to `pdb-type-server-guid-collision-b.yaml`, which references `C:\Users\tobia\code\tmp\b.pdb`.

## Integration Points
It integrates at the point where LLD caches or maps type-server PDBs. A robust implementation must keep enough identity, path, or content distinction to avoid importing `Foo` definitions for `Bar` references when GUID and age collide.

## Risks
The collision relies on deliberate identity duplication. Any deduplication keyed only by GUID and age may select the wrong PDB. The many generated attribute records make the final user type easy to overlook during manual maintenance.

## Test/Build Signals
Signals include successful parsing of the all-`F` GUID PDB, stable availability of `Bar` with unique name `.?AUBar@@`, and correct behavior when linked alongside the `a` collision fixtures.
