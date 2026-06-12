# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-corrupted-a.yaml

## Purpose
This AMD64 COFF YAML fixture models object `a.obj` referencing a corrupted type-server PDB. It is a negative or robustness input for LLD's handling of `LF_TYPESERVER2` records whose target PDB path names `bad-block-size.pdb`.

## Important APIs/Data Structures
The object contains `.debug$S` records for `main`, its local `f`, line records for `a.c`, an `S_UDT` for `Foo`, and an `S_BUILDINFO` record. The key type record is `.debug$T` `LF_TYPESERVER2` with GUID `{41414141-4141-4141-4141-414141414141}`, age `1`, and target path `C:\src\llvm-project\build\bad-block-size.pdb`.

## Control Flow
The debug stream describes `main`, emits its frame and stack-relative local, records source lines for `a.c`, and then points type resolution out to the type server. Code in `.text$mn` calls external `g`, while `.pdata` and `.xdata` describe unwind metadata for `main`.

## Dependencies
The fixture depends on CodeView type-server lookup behavior, AMD64 COFF relocation handling, and resilient PDB reader diagnostics for a corrupt referenced PDB. It also depends on external symbol `g` for the code relocation.

## Integration Points
It integrates with corrupted type-server tests together with the matching `pdb-type-server-corrupted-b.yaml`. LLD should attempt to load the referenced type server and surface an error or diagnostic without corrupting unrelated symbol and line handling.

## Risks
The object is intentionally close to the simple valid type-server fixture, so the distinguishing behavior is the referenced PDB path. If the path or GUID is normalized away during a test update, the negative coverage can disappear.

## Test/Build Signals
Signals include successful YAML-to-object conversion, four `.debug$S` relocations for `main`, one `.text$mn` relocation to `g`, three `.pdata` relocations, and a type-server load failure associated with `bad-block-size.pdb` rather than with the object's local debug records.
