# Research: sources/libabigail/tests/data/test-abidiff/test-crc-0.xml

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff/test-crc-0.xml`
Purpose: rich ABI XML baseline for kernel module symbol/CRC handling before CRCs are populated. At the top level it models one ELF corpus for `one_of_each.ko`, listing exported function and variable symbols without `crc` attributes; the embedded `abi-instr` blocks describe one small source TU (`one_of_each.c`) plus a very large generated/module TU (`one_of_each.mod.c`) with many Linux kernel structs, typedefs, pointers, and function types. Dependencies are libabigail’s XML schema, ELF symbol identity (`elf-symbol-id` links), and its ability to ingest large, highly connected kernel type graphs. Study note: despite the volume, the salient test surface is the absence of CRC metadata on otherwise identical exported symbols.
