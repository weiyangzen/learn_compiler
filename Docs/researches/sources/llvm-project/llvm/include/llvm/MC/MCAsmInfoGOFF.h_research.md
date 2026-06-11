# Research: sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoGOFF.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoGOFF.h`
Purpose: GOFF/zOS-specific assembly info subclass. Important symbols: constructor and `printSwitchToSection` override. Dependencies: `MCAsmInfo`, `MCSection`, `Triple`, `raw_ostream`. Integration role: isolates GOFF-specific section-printing rules from other object formats. Risks/study notes: minimal interface suggests much behavior is inherited from base flags set in the constructor, so implementation details matter for understanding z/OS syntax.
