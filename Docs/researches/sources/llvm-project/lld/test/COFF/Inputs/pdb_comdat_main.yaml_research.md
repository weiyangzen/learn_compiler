# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb_comdat_main.yaml

## Purpose
This AMD64 COFF YAML fixture is the main-object half of a COMDAT PDB test. It defines `main`, references `foo` and `bar`, includes global data debug records, and carries COMDAT function/debug sections for `foo`.

## Important APIs/Data Structures
The fixture uses standard CodeView records for `main`, `S_GDATA32` for `global`, file checksums for `pdb_comdat_main.c` and `foo.h`, and type records for `foo`, `main`, and `bar`. It contains COMDAT `.text$mn` and associated `.debug$S` sections using `IMAGE_COMDAT_SELECT_ANY` and `IMAGE_COMDAT_SELECT_ASSOCIATIVE`.

## Control Flow
The primary `.text$mn` for `main` has relative relocations to `foo` and `bar`. A second `.text$mn` holds COMDAT `foo` code with relocations to `global`. Associated debug records describe the COMDAT `foo` function from `foo.h`. `.pdata` and `.xdata` describe unwind state for `main`.

## Dependencies
The file depends on AMD64 relocation handling, COMDAT selection, associated-section retention, and CodeView/PDB module generation. It also depends on an external `bar` definition provided by the companion COMDAT fixture.

## Integration Points
It integrates with `pdb_comdat_bar.yaml` to test duplicate or competing COMDAT `foo` sections and their debug records. It also touches final global symbol generation through `global`, `main`, `foo`, and `bar`.

## Risks
The main and COMDAT sections share names, so tests depend on symbol table section numbers and auxiliary COMDAT metadata rather than names alone. Incorrect COMDAT handling can leave stale PDB lines for a discarded `foo` copy.

## Test/Build Signals
Signals include code relocations from `main` to both `foo` and `bar`, COMDAT selection metadata in the symbol table, associated debug relocations for `foo`, and correct source/checksum entries for both `pdb_comdat_main.c` and `foo.h`.
