# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-corrupted-b.yaml

## Purpose
This AMD64 COFF YAML fixture models object `b.obj` referencing the same corrupted type-server PDB as the companion `a` object. It verifies that consumers diagnose corrupted type-server data for a second module containing function `g`.

## Important APIs/Data Structures
The important structures are `.debug$S` subsections for `S_OBJNAME`, `S_COMPILE3`, `S_GPROC32_ID`, `S_FRAMEPROC`, `S_REGREL32`, `S_UDT`, `S_BUILDINFO`, line records, file checksums, and a string table. The `.debug$T` stream contains an `LF_TYPESERVER2` record with GUID `{41414141-4141-4141-4141-414141414141}`, age `1`, and path `C:\src\llvm-project\build\bad-block-size.pdb`.

## Control Flow
The object describes a single function `g` with stack-relative variable `p`, source line information for `b.c`, and user-defined type symbol `Foo`. Its type stream delegates actual type definitions to the referenced PDB. Relocations attach debug ranges to symbol `g`.

## Dependencies
The file depends on CodeView type-server resolution, AMD64 debug relocations, and object symbol table entries for `.debug$S`, `.debug$T`, `.text$mn`, and `g`.

## Integration Points
It is intended to be linked with `pdb-type-server-corrupted-a.yaml` in tests that verify consistent diagnostics across multiple users of a bad type server. It also exercises that a module with only local function code and no outgoing call still participates in type-server loading.

## Risks
The path to `bad-block-size.pdb` is the core negative trigger. Replacing it with the valid `ts.pdb` path would turn the fixture into the simple success case. Type index `4097` for `Foo` depends on the type-server record remaining first in `.debug$T`.

## Test/Build Signals
Expected signals are four `.debug$S` relocations resolving to `g`, correct function symbol emission for `g`, source checksum `8E8C92DB46478902EBEAEBFCFF15A6E0`, and a type-server corruption diagnostic tied to the referenced PDB.
