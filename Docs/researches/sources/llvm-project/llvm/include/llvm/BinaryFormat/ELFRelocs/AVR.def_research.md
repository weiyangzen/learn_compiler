# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/AVR.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/AVR.def`
Purpose: AVR relocation code list.

Important symbols/configuration: PC-relative widths, program-memory (`_PM`) variants, low/high/higher-byte immediate fixups, call/LDI forms, symbol-difference relocations, and I/O port relocations.

Dependencies: only `ELF_RELOC`.

Integration role: enum source for AVR ELF relocation handling.

Risks: many relocations encode byte-slice semantics (`LO8`, `HI8`, `HH8`, `GS`), so consumers must know AVR instruction encoding details.

Study notes: the naming makes the Harvard architecture split visible: several relocations are specifically for program-memory address materialization.
