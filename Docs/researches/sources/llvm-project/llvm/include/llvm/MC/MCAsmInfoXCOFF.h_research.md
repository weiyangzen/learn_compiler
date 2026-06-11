# Research: sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoXCOFF.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoXCOFF.h`
Purpose: XCOFF-specific asm info subclass. Important symbols: constructor, `printSwitchToSection`, `useCodeAlign`, and `isAcceptableChar` override for symbol naming rules. Dependencies: `MCAsmInfo`, section APIs, `Triple`. Integration role: enforces XCOFF syntax and identifier legality, which differs materially from ELF/Mach-O. Risks/study notes: symbol-character validation is overridden here, so XCOFF clients should not assume generic symbol-name acceptance.
