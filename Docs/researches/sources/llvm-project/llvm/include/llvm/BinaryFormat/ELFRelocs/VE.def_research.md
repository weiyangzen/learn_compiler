# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/VE.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/VE.def`
Purpose: VE relocation registry.

Important symbols/configuration: basic absolute/relative/high-low/GOT/GOTOFF/PLT forms, dynamic relocations, selected TLS entries, and call high/low relocations. Some spec-defined relocations are intentionally commented out.

Dependencies: only `ELF_RELOC`.

Integration role: enum source for VE ELF support.

Risks: commented-out relocations mean the file is a curated subset of the ABI, so readers should not assume exhaustive coverage.

Study notes: the comments explicitly tie the list to VE ABI documents and show that omission can be intentional, not accidental.
