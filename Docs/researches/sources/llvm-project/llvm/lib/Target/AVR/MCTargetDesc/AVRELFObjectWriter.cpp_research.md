# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRELFObjectWriter.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRELFObjectWriter.cpp`
Purpose: maps AVR fixup kinds and specifier-bearing data fixups to ELF relocation types.
Important symbols/configuration: `AVRELFObjectWriter::getRelocType()` handles generic `FK_Data_{1,2,4}` plus all AVR target fixups; constructor sets `ELF::EM_AVR` and `HasRelocationAddend=true`.
Dependencies: `AVRFixupKinds`, `AVRMCAsmInfo` specifier enums, ELF relocation constants.
Integration role: final translation layer from MC fixup semantics to ELF relocation numbers consumed by linkers.
Risks: exhaustive `switch` with `llvm_unreachable` default means new fixups/specifiers must be added everywhere or object emission breaks.
Study notes: pair this with `AVRAsmBackend.cpp` to understand both fixup encoding and relocation numbering.
