# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64ELFObjectWriter.cpp

Source group: `group-006425-2fff6902d14b`
Grouped report: `Docs/researches/groups/group-006425-2fff6902d14b_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64ELFObjectWriter.cpp`
- Purpose: maps AArch64 MC fixups plus `AArch64::Specifier` variants into concrete ELF relocation types, including LP64 vs ILP32 differences and newer authenticated/TLS relocation families.
- Core class: `AArch64ELFObjectWriter` extends `MCELFObjectTargetWriter` and overrides `getRelocType`, `needsRelocateWithSymbol`, and `sortRelocs`. Constructor selects 64-bit vs ILP32 ELF class and always uses RELA-style addends.
- Relocation selection: `getRelocType` first tags TLS symbols as `STT_TLS`, rejects invalid specifier/fixup combinations, then branches on PC-relative vs absolute fixups. It covers ADR/ADRP, branches, `ldr` literal, `add`-imm12, scaled load/store fixups, `movw`, TLS, GOT, GOTTPREL, TLSDESC, authenticated relocations, and memtag/function-init cases.
- ILP32 handling: `R_CLS` chooses `R_AARCH64_P32_*` vs `R_AARCH64_*`. `isNonILP32reloc` rejects relocation forms that have no ILP32 support, especially high-word `movw` fragments and some TLS cases.
- Symbol-vs-section relocation choice: `needsRelocateWithSymbol` forces symbol-based relocations for memtag globals, GOT-based relocations, `.gotpcrel`, and `.plt` references because linker semantics depend on the symbol identity.
- Relocation ordering: `sortRelocs` stable-partitions `R_AARCH64_PATCHINST` to the end so instruction-replacement relocations override operand-only relocations.
- Dependencies: tightly coupled to `AArch64FixupKinds.h`, `AArch64MCAsmInfo.h`, `AArch64MCTargetDesc.h`, ELF constants, and `MCSymbolELF`.
- Integration role: this is the ELF-side companion to `AArch64AsmBackend.cpp`: backend fixups define the encoded field shape, this file defines the relocation record emitted when resolution is deferred.
- Risks/study notes: the error surface is large because legality depends on fixup kind, checked-vs-`NC` variant, TLS model, authentication, and ILP32 mode. Many failure paths intentionally emit `R_AARCH64_NONE` after reporting an error.
