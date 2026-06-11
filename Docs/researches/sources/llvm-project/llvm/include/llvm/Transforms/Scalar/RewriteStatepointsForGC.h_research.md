# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/RewriteStatepointsForGC.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/RewriteStatepointsForGC.h`
Purpose: declares pass making GC relocations explicit via statepoint rewriting. Key symbols: `RewriteStatepointsForGC`, module `run`, function helper `runOnFunction(Function&, DominatorTree&, TargetTransformInfo&, const TargetLibraryInfo&)`. Dependencies: module/function analyses, GC/statepoint ecosystem. Integration: follows safepoint placement to rewrite calls/invokes into GC-aware forms with explicit relocation semantics. Risks/study notes: comments frame this as semantic rewriting for GC correctness, not a normal optimization.
