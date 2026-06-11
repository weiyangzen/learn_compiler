# Research: sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoELF.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoELF.h`
Purpose: ELF-specific `MCAsmInfo` specialization. Important symbols: `getStackSection`, `printSwitchToSection`, `useCodeAlign`, and `anchor()`. Dependencies: base asm info plus `MCContext` and `MCSection`. Integration role: drives ELF section-switch syntax and executable-stack section emission policy. Risks/study notes: stack-section selection is target/config dependent; ELF-specific alignment and section-printing behavior should be expected here rather than in generic code.
