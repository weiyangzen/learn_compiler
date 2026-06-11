# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/Hexagon.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/Hexagon.def`
Purpose: Hexagon relocation code registry.

Important symbols/configuration: branch-width PC-relative relocations, GP-relative relocations, GOT/GD/IE/LD/TPREL/DTPREL TLS families, dynamic relocations, and many `_X` instruction-packet forms.

Dependencies: only `ELF_RELOC`.

Integration role: source of Hexagon relocation enums.

Risks: Hexagon’s packed-instruction model leaks into relocation naming, so many relocations are instruction-form-specific; suffix-heavy tables are easy to regress.

Study notes: the ABI split between ordinary and `_X` variants is a useful clue that instruction encoding constraints matter as much as relocation arithmetic.
