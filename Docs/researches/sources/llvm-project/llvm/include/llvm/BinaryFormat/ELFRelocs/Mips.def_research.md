# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/Mips.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/Mips.def`
Purpose: MIPS relocation registry covering classic MIPS, MIPS16, and microMIPS forms.

Important symbols/configuration: standard HI16/LO16/GOT/CALL/TLS relocations, PC-relative scaled branch forms, MIPS16-specific entries, microMIPS entries, copy/jump-slot, and `R_MIPS_EH`.

Dependencies: only `ELF_RELOC`.

Integration role: enum source for one of LLVM’s most complex ELF relocation namespaces.

Risks: multiple ISA modes share the same file; numeric spaces are sparse and partly legacy; many relocations require pairing or mode awareness.

Study notes: the table reflects MIPS ABI fragmentation directly. Watch the separation between base MIPS, `R_MIPS16_*`, and `R_MICROMIPS_*`.
