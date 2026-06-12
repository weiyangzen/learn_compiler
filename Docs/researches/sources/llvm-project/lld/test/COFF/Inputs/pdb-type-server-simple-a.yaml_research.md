# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-simple-a.yaml

## Purpose
This AMD64 COFF YAML fixture is the `a.obj` half of a simple valid type-server scenario. It defines `main`, references external `g`, and delegates type definitions for `Foo` to `ts.pdb`.

## Important APIs/Data Structures
Important records include `S_OBJNAME`, `S_COMPILE3`, `S_GPROC32_ID`, `S_FRAMEPROC`, `S_REGREL32` for local `f`, `S_UDT` for `Foo`, `S_BUILDINFO`, and line records for `a.c`. The key type record is `LF_TYPESERVER2` with GUID `{41414141-4141-4141-4141-414141414141}`, age `1`, and name `C:\src\llvm-project\build\ts.pdb`.

## Control Flow
The object describes `main` and its local debug state, emits a `.text$mn` relocation calling `g`, and supplies unwind metadata through `.xdata` and `.pdata`. Type resolution flows from the local `S_UDT` to the external type server.

## Dependencies
The fixture depends on AMD64 COFF relocations, CodeView symbol records, type-server PDB loading, and an external symbol `g` supplied by a companion object. The `.pdata` records depend on labels and unwind symbols staying aligned with `main`.

## Integration Points
It integrates with `pdb-type-server-simple-b.yaml` and `pdb-type-server-simple-ts.yaml`. Together they test importing shared type definitions once while linking two object modules that reference the same type-server identity.

## Risks
Changing the GUID, age, or PDB path can disconnect this object from the simple type-server stream. The local `S_UDT` type index assumes the type-server record occupies the first object type index.

## Test/Build Signals
Signals include resolution of four `.debug$S` relocations to `main`, one code relocation to `g`, three `.pdata` relocations, import of `Foo` from `ts.pdb`, and stable line/checksum data for `a.c`.
