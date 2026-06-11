# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/PowerPC64.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/PowerPC64.def`
Purpose: PPC64 relocation registry, also hardened against glibc macro collisions.

Important symbols/configuration: extensive `#undef` prelude, classic and 64-bit address relocations, TOC/DS forms, TLS families, newer PC-relative forms like `PCREL34`, and `IRELATIVE`/`REL16*`.

Dependencies: `ELF_RELOC`; same macro-hygiene issue as PPC32.

Integration role: source of PPC64 relocation constants for readers/writers/linkers.

Risks: TOC and DS relocations are PPC64-specific semantic traps; macro pollution and ABI evolution around newer PC-relative relocations are the main maintenance points.

Study notes: compare with PPC32 to see how TOC-based addressing expands the relocation vocabulary substantially.
