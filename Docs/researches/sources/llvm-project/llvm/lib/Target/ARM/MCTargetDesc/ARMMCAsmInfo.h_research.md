# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCAsmInfo.h

Source group: `group-006488-1644c502fdcb`
Grouped report: `Docs/researches/groups/group-006488-1644c502fdcb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCAsmInfo.h`
- Purpose: declares ARM-specific `MCAsmInfo` subclasses and the ARM target-specifier namespace used in expressions and relocations.
- Important symbols: `ARMMCAsmInfoDarwin`, `ARMELFMCAsmInfo`, `ARMCOFFMCAsmInfoMicrosoft`, and `ARMCOFFMCAsmInfoGNU` all override `printSpecifierExpr` and disable relocatable evaluation of ARM specifier expressions; `ARM::Specifier` enum defines `S_HI16`, `S_LO16`, TLS/GOT/PLT/FDPIC specifiers, and COFF/section-relative forms.
- Dependencies: `MCAsmInfoCOFF/Darwin/ELF`, `MCExpr`, `MCAssembler`, and `MCValue`.
- Integration role: this header is the shared contract between parser/specifier-expression creation, asm-info printing, backend fixup handling, and ELF/COFF relocation writers.
- Risks/study notes: the enum starts at `MCSymbolRefExpr::FirstTargetSpecifier`, so numbering must remain coordinated with generic MC infrastructure; `evaluateAsRelocatableImpl` always returning `false` means target specifier expressions are intentionally preserved rather than folded during generic MC evaluation.
