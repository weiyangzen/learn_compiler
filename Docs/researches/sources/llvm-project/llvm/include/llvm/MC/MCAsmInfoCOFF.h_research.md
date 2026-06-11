# Research: sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoCOFF.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoCOFF.h`
Purpose: COFF-specific `MCAsmInfo` subclasses. Important symbols: `MCAsmInfoCOFF` plus `MCAsmInfoMicrosoft` and `MCAsmInfoGNUCOFF`, with overridden `printSwitchToSection` and `useCodeAlign`, and `anchor()` virtual anchors. Dependencies: base `MCAsmInfo`, `MCSection`, `Triple`, `raw_ostream`. Integration role: differentiates generic COFF rules from Microsoft vs GNU dialect/policy variants. Risks/study notes: header exposes no extra fields, so most behavior is constructor-driven in implementation; the split implies subtle dialect differences despite shared object format.
