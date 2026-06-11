# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64AsmBackend.cpp

Source group: `group-006425-2fff6902d14b`
Grouped report: `Docs/researches/groups/group-006425-2fff6902d14b_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64AsmBackend.cpp`
- Purpose: MC assembler backend for AArch64. It defines fixup metadata, applies encoded fixups into instruction/data bytes, chooses object writers for Mach-O/ELF/COFF, and implements target-specific NOP emission and Darwin compact unwind generation.
- Fixup handling: `getFixupKindInfo` maps AArch64 fixup enums to bit offsets/sizes. `getFixupKindNumBytes`, `getFixupKindContainereSizeInBytes`, `AdrImmBits`, and `adjustFixupValue` implement the encoding rules, range checks, alignment checks, and COFF/ELF-specific behavior for branches, ADR/ADRP, load/store immediates, and `movw`.
- Relocation policy: `shouldForceRelocation` forces unresolved handling for `ADRP` because page-relative outcome depends on final placement. `applyFixup` calls `maybeAddReloc`, skips literal relocation fixups, handles authenticated 64-bit ELF reloc payloads, patches little- or big-endian bytes, and toggles MOVZ/MOVN selection for signed `movw` immediates.
- Output helpers: `writeNopData` emits zero padding for misaligned prefixes and then canonical A64 NOP words (`0xd503201f`).
- Darwin-specific logic: `DarwinAArch64AsmBackend::generateCompactUnwindEncoding` translates a restricted CFI pattern into compact unwind encodings. It recognizes frameless leaf functions and canonical FP/LR-based frame layouts with ordered X19-X28 and D8-D15 save pairs; otherwise it falls back to DWARF.
- Object-format integration: `createAArch64leAsmBackend` and `createAArch64beAsmBackend` pick `DarwinAArch64AsmBackend`, `COFFAArch64AsmBackend`, or `ELFAArch64AsmBackend` based on `Triple`; ELF big-endian support is explicitly restricted to ELF.
- Dependencies: uses `AArch64FixupKinds.h`, `AArch64MCAsmInfo.h`, `AArch64MCTargetDesc.h`, `Utils/AArch64BaseInfo.h`, Mach-O helpers, and core MC abstractions.
- Risks/study notes: this file is format-sensitive. COFF has several unresolved-fixup masking rules and stricter PC-relative offset constraints. Big-endian handling is special-cased because instructions stay little-endian. Compact unwind acceptance is intentionally narrow and silently falls back to DWARF for unsupported CFI sequences.
