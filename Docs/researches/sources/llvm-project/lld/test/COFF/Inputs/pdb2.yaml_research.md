# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb2.yaml

## Purpose
This AMD64 COFF YAML fixture models the companion object from `ret42-sub.c` that defines function `foo`. It supports PDB tests that link a caller object with a callee object while preserving separate source and debug metadata.

## Important APIs/Data Structures
The file includes `.debug$S` records for `S_OBJNAME`, `S_COMPILE3`, `S_GPROC32_ID` for `foo`, `S_FRAMEPROC`, `S_PROC_ID_END`, line records, file checksum, string table, and `S_BUILDINFO`. The `.debug$T` stream defines `foo`'s procedure and function id plus build-info string records.

## Control Flow
The `.text$mn` section defines the code for `foo`. Debug records describe the function, point line information at `ret42-sub.c`, and use four relocations to associate symbol records and line records with `foo`.

## Dependencies
The object depends on AMD64 COFF object generation and CodeView type/symbol support. It has no outgoing code relocation, making it a provider for the caller in `pdb1.yaml`.

## Integration Points
It integrates with `pdb1.yaml` as the external `foo` definition. In final PDB generation, it should appear as a separate module with its own object name, source file, checksum, and build-info records.

## Risks
Because this fixture is simple, accidental removal of line or checksum records can go unnoticed unless PDB checks inspect source file metadata. Type index changes can also affect the `S_GPROC32_ID` function type reference.

## Test/Build Signals
Signals include a defined external `foo` symbol, four `.debug$S` relocations to `foo`, checksum `EC2D89EFF5A1FEB6B74EE4D79074072F` for `ret42-sub.c`, and stable function id/type records for `foo`.
