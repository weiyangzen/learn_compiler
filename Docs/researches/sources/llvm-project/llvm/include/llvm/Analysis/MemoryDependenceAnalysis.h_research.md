# Research: sources/llvm-project/llvm/include/llvm/Analysis/MemoryDependenceAnalysis.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/MemoryDependenceAnalysis.h`
- Purpose: declares lazy, cached memory dependence analysis returning local or non-local clobber/def information for memory operations.
- Important symbols: `MemDepResult` with `Clobber/Def/NonLocal/NonFuncLocal/Unknown`, `NonLocalDepEntry`, `NonLocalDepResult`, `MemoryDependenceResults`, `getDependency`, `getNonLocalCallDependency`, `getNonLocalPointerDependency`, `removeInstruction`, `invalidateCachedPointerInfo`, `getPointerDependencyFrom`, `getInvariantGroupPointerDependency`, wrapper/analysis pass types.
- Dependencies: relies on `AliasAnalysis`, `MemoryLocation`, `PredIteratorCache`, `DominatorTree`, `AssumptionCache`, `TargetLibraryInfo`, and `EarliestEscapeAnalysis`.
- Integration role: supplies higher-level passes with “what memory op defines/clobbers this access?” answers, using multiple caches plus reverse maps to keep removals coherent.
- Risks/study notes: the cache topology is complex (`LocalDeps`, non-local pointer deps, reverse maps, dirty entries); incremental invalidation correctness is the main thing to inspect in implementation. `MemDepResult::Invalid` is intentionally internal cache state, not a public result kind.
