# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYELFObjectWriter.cpp

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYELFObjectWriter.cpp`
- Purpose: maps MC fixups/specifiers to CSKY ELF relocation types.
- Important symbols/configuration: `CSKYELFObjectWriter::getRelocType`, `needsRelocateWithSymbol`, and `createCSKYELFObjectWriter`; handles both generic `FK_Data_4` and target fixup kinds, including TLS, GOT, PLT, DOFFSET, and PC-relative branch/literal relocations.
- Dependencies: uses fixup enums, specifier kinds from `CSKYMCAsmInfo.h`, ELF constants, and `MCSymbolELF` for TLS symbol typing.
- Integration role: final relocation selection stage for object emission. It must agree with `CSKYMCInstLower` specifiers and `CSKYAsmBackend` fixup encodings.
- Risks: many cases report an error and return `R_CKCORE_NONE`; unsupported combinations will fail late during assembly/object emission. TLS handling depends on both specifier value and symbol type mutation.
- Study notes: compare the `FK_Data_4` specifier handling with `lowerSymbolOperand`; they are two halves of the same relocation-selection path.
