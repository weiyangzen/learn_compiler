# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOCtxProfLowering.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOCtxProfLowering.h`
Purpose: declares contextual PGO instrumentation lowering and a helper pass preventing inlining of non-prevailing copies. Key symbols: `PGOCtxProfLoweringPass`, static `isCtxIRPGOInstrEnabled`, `NoinlineNonPrevailing`. Dependencies: module PM. Integration: supports contextual IR PGO and protects GUID/profile consistency across ThinLTO/linking by blocking inlining of overrideable copies. Risks/study notes: comments make cross-link prevailing-copy semantics central; this is profile-correctness plumbing, not just profitability tuning.
