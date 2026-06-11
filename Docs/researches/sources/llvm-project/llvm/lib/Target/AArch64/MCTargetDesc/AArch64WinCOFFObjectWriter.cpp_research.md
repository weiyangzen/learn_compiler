# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64WinCOFFObjectWriter.cpp

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64WinCOFFObjectWriter.cpp`
- **Purpose / symbols:** Maps AArch64 MC fixups and specifiers to Windows COFF relocation types. `getRelocType` handles cross-section limitations, validates allowed specifiers, and selects `IMAGE_REL_ARM64_*` relocation codes for data, page/base, page-offset, section-relative, and branch fixups.
- **Dependencies / integration:** Depends on AArch64 fixup kinds, `AArch64MCAsmInfo` specifiers, `MCWinCOFFObjectWriter`, and `MCAsmBackend` fixup metadata. This is the COFF analog of the Mach-O object writer but with stricter relocation repertoire.
- **Risks / study notes:** COFF support is intentionally narrower: unsupported specifiers and expressions are hard errors. The `FK_Data_8` cross-section workaround lowering to `REL32` is a notable policy choice that instrumentation or generic MC code may rely on.
