# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-guid-collision-a-pdb.yaml

## Purpose
This YAML file represents a PDB type-server stream for the `a` side of a GUID collision test. It intentionally uses GUID `{FFFFFFFF-FFFF-FFFF-FFFF-FFFFFFFFFFFF}` and age `1`, matching the companion `b` PDB while carrying different user type content.

## Important APIs/Data Structures
The file's central structure is a PDB `TpiStream` with many CodeView type records. It includes `Foo` and a large set of MSVC attribute-related structures and enums such as `__vc_attributes::moduleAttribute`, `event_receiverAttribute`, `aggregatableAttribute`, `threadingAttribute`, `usageAttribute`, `v1_alttypeAttribute`, and `event_sourceAttribute`.

## Control Flow
There is no executable control flow. The consumer reads the PDB header identity, then walks the TPI records to resolve type indices requested by object files. The final records define `Foo`, including field list/member information and a completed structure corresponding to the object-side `S_UDT` reference.

## Dependencies
This file depends on PDB YAML support for `TpiStream`, CodeView type record parsing, and type-server matching by GUID plus age. It is coupled to `pdb-type-server-guid-collision-a.yaml`, which names `a.pdb` with the same GUID.

## Integration Points
It integrates with LLD's type-server import path. The key integration point is collision handling: this file and the `b` PDB share identity fields, so the linker must not assume matching GUID and age always imply identical type content when paths or modules differ.

## Risks
The file is large and mostly composed of generated MSVC attribute type records, making accidental edits hard to review. The collision test relies on both the shared GUID and the unique final `Foo` records; changing either can weaken the scenario.

## Test/Build Signals
Signals include successful PDB YAML parsing, recognition of age `1` and all-`F` GUID, availability of `Foo` with unique name `.?AUFoo@@`, and deterministic handling when another type-server YAML with the same identity defines `Bar` instead.
