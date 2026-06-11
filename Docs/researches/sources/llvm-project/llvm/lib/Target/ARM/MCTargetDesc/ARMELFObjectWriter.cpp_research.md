# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMELFObjectWriter.cpp

Source group: `group-006488-1644c502fdcb`
Grouped report: `Docs/researches/groups/group-006488-1644c502fdcb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMELFObjectWriter.cpp`
- Purpose: maps ARM ELF fixups/specifiers to concrete ELF relocation types and decides when relocations must stay symbol-based instead of section-relative.
- Important symbols: `ARMELFObjectWriter::getRelocType` is the main relocation selector for data, branches, movw/movt, Thumb ALU fragments, TLS, GOT, FDPIC, and PREL31 forms; `needsRelocateWithSymbol` preserves Thumb-bit semantics and conservatively keeps most relocations symbol-relative.
- Dependencies: `ARMFixupKinds.h`, `ARMMCAsmInfo.h` specifier enums, `MCValue`, `MCSymbolELF`, `object::getELFRelocationTypeName`, and `MCELFObjectTargetWriter`.
- Integration role: consumes fixup kinds/specifiers produced by parser/backend code and converts them into ARM ELF ABI relocations consumed by linkers.
- ABI-specific behavior: TLS-related specifiers mark the target symbol as `STT_TLS`; FDPIC-only relocations are accepted only when `OSABI == ELFOSABI_ARM_FDPIC`, otherwise a diagnostic is emitted.
- Risks/study notes: relocation selection depends on both `IsPCRel` and ARM-specific `Target.getSpecifier()`, not just fixup kind; the symbol-vs-section decision is intentionally conservative, so changing it can break Thumb interworking or linker expectations.
