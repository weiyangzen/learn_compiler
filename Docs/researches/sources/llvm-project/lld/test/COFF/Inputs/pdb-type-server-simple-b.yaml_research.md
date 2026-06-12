# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-simple-b.yaml

## Purpose
This AMD64 COFF YAML fixture is the `b.obj` half of the simple valid type-server scenario. It defines function `g`, includes a local pointer-like variable `p`, and references the same `ts.pdb` type server as the `a` fixture.

## Important APIs/Data Structures
The object uses `.debug$S` records for compiler metadata, function `g`, frame information, local `p`, line data for `b.c`, file checksums, `S_UDT` for `Foo`, and build information. Its `.debug$T` stream contains one `LF_TYPESERVER2` record with GUID `{41414141-4141-4141-4141-414141414141}`, age `1`, and path `C:\src\llvm-project\build\ts.pdb`.

## Control Flow
Debug records open and close the `g` procedure, bind stack-relative local `p`, and associate the function with source lines from `b.c`. The type stream delegates `Foo` to the type-server PDB. Unlike the `a` object, there is no outgoing code relocation from `.text$mn`.

## Dependencies
The fixture depends on CodeView symbol parsing, AMD64 `SECREL` and `SECTION` relocations for debug ranges, and type-server import. It is linked conceptually with `pdb-type-server-simple-a.yaml` to satisfy the `g` reference.

## Integration Points
This file integrates with simple type-server tests as the provider of `g` and as another user of `Foo`. It checks that multiple modules can share one type-server PDB without duplicate or inconsistent type import.

## Risks
The object is structurally similar to corrupted and collision fixtures. The difference is the valid `ts.pdb` target; careless path edits can change the test class. The `S_UDT` index must stay consistent with the type-server reference.

## Test/Build Signals
Signals include four `.debug$S` relocations resolving to `g`, source checksum `0658FA6CC9F4A8B357428AE1BDADB445`, and successful type import from the shared type-server PDB.
