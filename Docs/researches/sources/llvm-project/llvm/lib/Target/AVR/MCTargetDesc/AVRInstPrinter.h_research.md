# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRInstPrinter.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRInstPrinter.h`
Purpose: declares the AVR instruction printer.
Important symbols/configuration: overrides `printInst`; helper methods for operand, pcrel, `memri`; static `getPrettyRegisterName`.
Dependencies: `MCInstPrinter`, `AVRMCTargetDesc`.
Integration role: interface consumed by target registration in `AVRMCTargetDesc.cpp`.
Risks: relies on generated declarations for mnemonic and alias printing.
Study notes: header mirrors the custom formatting seams implemented in `.cpp`.
