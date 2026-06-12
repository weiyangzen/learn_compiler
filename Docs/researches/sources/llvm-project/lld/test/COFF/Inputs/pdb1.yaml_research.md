# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb1.yaml

## Purpose
This AMD64 COFF YAML fixture models a main object from `ret42-main.c` with CodeView debug data and a call to external function `foo`. It is a general PDB input for testing function symbols, line records, build info, and cross-object calls.

## Important APIs/Data Structures
The fixture uses `.debug$S` records for object name, compiler info, procedure `main`, frame info, line records, file checksum, string table, and build info. Its `.debug$T` stream includes argument lists, procedure types, pointer types, function ids for `main` and `foo`, string ids, a substring list, and build info.

## Control Flow
The `.text$mn` section contains `main` and has a relative relocation to `foo`. `.debug$S` relocations bind procedure and line records to `main`, while `.pdata` relocations describe exception/unwind ranges through `$LN3` and `$unwind$main`.

## Dependencies
The object depends on AMD64 COFF relocation handling, CodeView symbol/type parsing, and an external `foo` symbol. It embeds default library directives and standard unwind sections used by Windows x64 objects.

## Integration Points
It integrates with `pdb2.yaml`, which defines `foo`. Together they exercise final PDB generation for multiple modules, cross-object references, and type records that mention both functions.

## Risks
Relocation offsets in `.debug$S`, `.text$mn`, and `.pdata` are tightly coupled to section contents. The function id records for both `main` and `foo` are useful for cross-module type references, so removing either can reduce coverage.

## Test/Build Signals
Signals include a resolved code relocation to `foo`, four debug relocations to `main`, three `.pdata` relocations, checksum `C538722F63570DF6705DDE06FE96E5D1` for `ret42-main.c`, and correct global symbols for `main`, `foo`, `$LN3`, and `$unwind$main`.
