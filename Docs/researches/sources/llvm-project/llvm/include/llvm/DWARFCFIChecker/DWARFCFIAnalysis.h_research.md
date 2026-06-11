# Research: sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIAnalysis.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIAnalysis.h`
Purpose: per-instruction DWARF CFI validator with a deliberately simplified rule model.

Key symbols/config: constructor takes `MCContext`, `MCInstrInfo`, EH mode, and prologue directives; `update` consumes one `MCInst` plus associated `MCCFIInstruction`s; helpers `checkRegDiff` and `checkCFADiff` compare previous/next `dwarf::UnwindRow`s against written registers. Dependencies/integration: uses MC layer metadata, `DWARFCFIState`, and DWARF unwind-table abstractions. Risks/study notes: comments clearly limit the analysis to register-modification awareness; warnings vs errors hinge on structural/offset changes, so false positives/negatives are possible for more semantic unwind effects.
