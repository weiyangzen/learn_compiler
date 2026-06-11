# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCAsmInfo.h

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCAsmInfo.h`
- **Purpose / symbols:** Declares the per-object-format `MCAsmInfo` subclasses and the AArch64 relocation-specifier enum space. It also defines `AArch64AuthMCExpr`, a specialized `MCSpecifierExpr` carrying PAC discriminator, key, and address-diversity state.
- **Dependencies / integration:** Connects low-level MC expression handling to assembler syntax and object writers. The `Specifier` enum is shared across parsing, printing, fixup classification, and Mach-O/COFF relocation selection.
- **Risks / study notes:** The bit-packed `Specifier` enum is foundational; helper functions like `getSymbolLoc`, `getAddressFrag`, and `isNotChecked` assume stable encoding layout. `AArch64AuthMCExpr` is small but security-relevant because it carries pointer-authentication metadata into emission.
