# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalMerge.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalMerge.h`
- Purpose: declares a module pass that merges global variables to improve code size / addressability, parameterized by `GlobalMergeOptions`.
- Important symbols: `GlobalMergeOptions` fields control offset threshold, minimum size, grouping by use, treatment of single-use, external globals, constant globals, aggressive constant merging, and `SizeOnly` mode. `GlobalMergePass` is an `OptionalPassInfoMixin`.
- Dependencies: uses `TargetMachine` and new-PM `Module`/`ModuleAnalysisManager`.
- Integration role: target-aware IR-level transformation intended to run early enough that codegen/asm emission can still see merged globals; comment notes it must run before `AsmPrinterPass::doInitialization`.
- Risks/invariants: heuristics are explicitly approximate (`FIXME` on offset inference and size heuristics). Option combinations materially change ABI/layout-sensitive behavior around external or constant globals, so downstream codegen/linker assumptions matter.
- Study notes: this header is mostly policy surface; behavior details will live in implementation and target-specific callers that populate `GlobalMergeOptions`.
