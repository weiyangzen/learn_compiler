# Research: sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIState.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIState.h`
Purpose: mutable wrapper around a current unwind row updated only by CFI directives.

Key symbols/config: `getCurrentUnwindRow`, `update(const MCCFIInstruction&)`, internal `convert(MCCFIInstruction)` to `dwarf::CFIProgram`; state held as `dwarf::UnwindRow Row`, `MCContext *Context`, `IsInitiated`. Dependencies/integration: supports `DWARFCFIAnalysis` by abstracting directive application and diagnostic emission. Risks/study notes: unsupported or invalid directives are ignored after reporting, so callers must tolerate unchanged state.
