# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/Cloning.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/Cloning.h`
- Purpose: broad cloning/inlining/extraction support for modules, functions, blocks, loops, profiles, metadata, and noalias scopes.
- Important symbols/config: module/function/block cloning APIs, `ClonedCodeInfo` (tracks calls, memprof metadata, dynamic allocas, operand-bundle callsites, simplification status), `CloneFunctionChangeType`, `InlineFunctionInfo`, inlining entry points (`CanInlineCallSite`, `InlineFunction`, `InlineFunctionImpl`), loop cloning helpers, and noalias-scope clone/adaptation APIs.
- Dependencies/integration: touches `ValueMapper`, `AssumptionCache`, `InlineCost`, BFI/PSI, `AAResults`, `OptimizationRemarkEmitter`, contextual profile, `LoopInfo`, `DominatorTree`, debug metadata, and noalias metadata.
- Risks/study notes: API surface distinguishes exact clone vs clone-and-prune; metadata cloning rules change across modules and may implicitly upgrade “local changes” to broader metadata cloning when debug info references `DISubprogram`; many callers must maintain/consume `VMap` correctly.
