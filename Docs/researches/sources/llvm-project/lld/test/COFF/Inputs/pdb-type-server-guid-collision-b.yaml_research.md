# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-guid-collision-b.yaml

## Purpose
This AMD64 COFF YAML fixture is the object-side input for the `b.pdb` half of the type-server GUID collision test. It defines global variable `bar_gv` of type `Bar` while referencing a type server with the same GUID and age as the `a` fixture.

## Important APIs/Data Structures
Important records include `S_OBJNAME`, `S_COMPILE3`, `S_GDATA32` for `bar_gv`, `S_UDT` for `Bar`, and `S_BUILDINFO`. Its only type record is `LF_TYPESERVER2`, with GUID `{FFFFFFFF-FFFF-FFFF-FFFF-FFFFFFFFFFFF}`, age `1`, and path `C:\Users\tobia\code\tmp\b.pdb`.

## Control Flow
The fixture contributes `.bss` storage for `?bar_gv@@3UBar@@A` and debug records that describe it. Debug relocations resolve the global data symbol, while type resolution is delegated to the referenced type-server PDB.

## Dependencies
It depends on COFF symbol table support, AMD64 section-relative relocations, and type-server PDB loading. The supporting sections `.chks64`, `@comp.id`, `@feat.00`, and `@vol.md` preserve compiler-like object shape.

## Integration Points
This object integrates with `pdb-type-server-guid-collision-b-pdb.yaml` and with the `a` collision pair. It stresses LLD's type-server cache, UDT import logic, and global data symbol emission when two PDBs report the same identity.

## Risks
If type-server cache lookup is keyed too narrowly, `Bar` can resolve to `Foo` or vice versa. The fixture's value is also tied to the path being `b.pdb`; changing it to `a.pdb` would collapse the two halves of the collision test.

## Test/Build Signals
Expected signals are two `.debug$S` relocations targeting `?bar_gv@@3UBar@@A`, import of `Bar` rather than `Foo`, and stable behavior when the linker sees both collision objects in the same link.
