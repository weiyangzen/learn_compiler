# Research: sources/llvm-project/llvm/lib/Analysis/MemoryDependenceAnalysis.cpp

Source group: `group-006257-c04a7c5498c2`
Grouped report: `Docs/researches/groups/group-006257-c04a7c5498c2_research.md`

## `sources/llvm-project/llvm/lib/Analysis/MemoryDependenceAnalysis.cpp`
- Purpose: Implements lazy, cached memory-dependence queries: for a memory operation, find the preceding local or non-local instruction it depends on.
- Important symbols/configuration: `MemoryDependenceResults`, `GetLocation`, `getDependency`, `getSimplePointerDependencyFrom`, `getCallDependencyFrom`, `getNonLocalCallDependency`, `getNonLocalPointerDependency`, `getNonLocalPointerDepFromBB`, cache/reverse-cache maps, `BlockScanLimit`, `BlockNumberLimit`, `CacheGlobalLimit`.
- Dependencies: Built on `AliasAnalysis`, `MemoryLocation`, `MemoryBuiltins` (`getFreedOperand`), `PHITransAddr`, `AssumptionAnalysis`, `TargetLibraryInfo`, `DominatorTreeAnalysis`, and predecessor caching.
- Integration role: Provides both local block scans and inter-block propagation with PHI translation, plus invalidation/update support when instructions are removed. It supports both the new pass manager (`MemoryDependenceAnalysis`) and legacy wrapper pass (`MemoryDependenceWrapperPass`).
- Risks: Correctness and performance hinge on cache coherence and reverse-map maintenance. Queries degrade to `Unknown` or conservative clobbers on scan/block limits, ordered atomics/volatiles, critical-edge PHI translation conflicts, or cache conflicts. Invariant-group and invariant-load special handling adds another correctness-sensitive path.
- Study notes: `GetLocation` defines the normalization boundary for the whole analysis. For behavior, read `getSimplePointerDependencyFrom()` first, then the non-local machinery. `removeInstruction()` is the key maintenance routine if you need to understand how cached results survive IR mutation.
