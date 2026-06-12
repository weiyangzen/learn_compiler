# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb_comdat_bar.yaml

## Purpose
This AMD64 COFF YAML fixture models a `bar` object with COMDAT and associated debug information. It is designed to test PDB behavior when code and debug sections participate in COMDAT selection.

## Important APIs/Data Structures
The object includes normal `.debug$S` records for `bar`, global data `global`, line records for `pdb_comdat_bar.c`, and file checksum data for both that C file and `foo.h`. It also contains a COMDAT `.text$mn` section with `IMAGE_COMDAT_SELECT_ANY` and an associated COMDAT `.debug$S` section with `IMAGE_COMDAT_SELECT_ASSOCIATIVE`.

## Control Flow
The primary `bar` function metadata is emitted first. Later, a COMDAT function `foo` from `foo.h` is represented by a separate `.text$mn` section and associated `.debug$S` subsection. Code relocations reference `foo` and `global`, and unwind metadata describes `bar`.

## Dependencies
The fixture depends on COMDAT selection logic, associative COMDAT handling, AMD64 relocations, CodeView line/symbol records, and global data symbol handling. The symbol table must preserve section associations and selection modes.

## Integration Points
It integrates with `pdb_comdat_main.yaml`, which has overlapping COMDAT content. LLD must select or discard COMDAT sections while keeping PDB debug records consistent with the chosen code sections.

## Risks
Associative debug COMDAT sections are easy to mishandle: retaining debug for discarded code or dropping debug for selected code both produce incorrect PDB output. The repeated `.text$mn` and `.debug$S` names make section-number associations critical.

## Test/Build Signals
Signals include correct recognition of `IMAGE_COMDAT_SELECT_ANY` and `IMAGE_COMDAT_SELECT_ASSOCIATIVE`, relocation resolution for `bar`, `foo`, and `global`, and PDB output that does not duplicate or orphan `foo.h` debug records after COMDAT selection.
