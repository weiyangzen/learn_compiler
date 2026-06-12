# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-guid-collision-a.yaml

## Purpose
This AMD64 COFF YAML fixture is the object-side input for the `a.pdb` half of a type-server GUID collision test. It defines global variable `foo_gv` of type `Foo` and references a type server whose GUID collides with another PDB.

## Important APIs/Data Structures
The file contains `.debug$S` records for object metadata, compiler metadata, global data `S_GDATA32` named `foo_gv`, an `S_UDT` for `Foo`, and `S_BUILDINFO`. The `.debug$T` stream contains `LF_TYPESERVER2` with GUID `{FFFFFFFF-FFFF-FFFF-FFFF-FFFFFFFFFFFF}`, age `1`, and path `C:\Users\tobia\code\tmp\a.pdb`.

## Control Flow
There is no function body; the object primarily contributes debug and data metadata. The `.bss` section holds the storage for `?foo_gv@@3UFoo@@A`, and `.debug$S` relocations bind the global data record to that symbol. Type resolution then flows through `LF_TYPESERVER2` to `a.pdb`.

## Dependencies
The fixture depends on AMD64 COFF symbol handling, `.bss` data symbol relocation, and PDB type-server import. It also includes bookkeeping sections such as `.chks64`, `@comp.id`, `@feat.00`, and `@vol.md`.

## Integration Points
It integrates with `pdb-type-server-guid-collision-a-pdb.yaml` for the actual `Foo` type and with the `b` collision pair for testing duplicate type-server identities. LLD's global symbol and type import paths both touch this object.

## Risks
The all-`F` GUID is deliberately non-unique in the fixture set; changing it removes collision coverage. The mangled symbol name encodes `Foo`, so renaming the UDT or global without updating the symbol breaks the intended relationship.

## Test/Build Signals
Signals include successful resolution of two `.debug$S` relocations to `?foo_gv@@3UFoo@@A`, recognition of `Foo` through the type server, and distinct treatment from the `Bar` object despite the shared GUID and age.
