# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOCtxProfFlattening.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOCtxProfFlattening.h`
Purpose: declares contextual PGO profile-flattening pass. Key symbols: `PGOCtxProfFlatteningPass(bool IsPreThinlink)`, stored `IsPreThinlink`, `run(Module&, ModuleAnalysisManager&)`. Dependencies: module PM. Integration: pass is phase-sensitive around ThinLTO, with explicit pre-thinlink mode encoded in constructor state. Risks/study notes: flattening behavior likely differs across LTO stages; that staging is the only visible control.
