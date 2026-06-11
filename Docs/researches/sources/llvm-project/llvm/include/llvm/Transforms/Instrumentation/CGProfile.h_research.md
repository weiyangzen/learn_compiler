# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/CGProfile.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/CGProfile.h`
Purpose: declares the call-graph profile pass entry point. Key symbols: `CGProfilePass(bool InLTO)`, `run(Module&, ModuleAnalysisManager&)`, private `InLTO`. Dependencies: new PM module infrastructure only in this header. Integration: module pass likely attaching/using call-graph profile metadata, with LTO-sensitive behavior exposed at construction. Risks/study notes: interface is minimal; the only visible policy knob is `InLTO`, so implementation likely branches substantially on LTO mode.
