# Research: sources/llvm-project/llvm/include/llvm/Analysis/MemoryBuiltins.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/MemoryBuiltins.h`
- Purpose: central declaration surface for identifying allocation/free builtins and for statically or dynamically reasoning about object sizes/offsets.
- Important symbols: allocation classifiers (`isAllocationFn`, `isAllocLikeFn`, `isReallocLikeFn`, `getFreedOperand`, `getAllocSize`, `getAllocationFamily`), `ObjectSizeOpts`, `getObjectSize`, `getBaseObjectSize`, `lowerObjectSizeCall`, `ObjectSizeOffsetVisitor`, `ObjectSizeOffsetEvaluator`, `SizeOffsetAPInt`, `OffsetSpan`, `SizeOffsetValue`.
- Dependencies: touches many IR/value forms (`AllocaInst`, `LoadInst`, `PHINode`, `GEPOperator`, intrinsics), `TargetLibraryInfo`, `AAResults`, `DataLayout`, and `IRBuilder`.
- Integration role: shared substrate for alias analysis, bounds/objectsize lowering, optimization legality, and abstract interpretation over allocator behavior.
- Risks/study notes: this header mixes pure queries with IR-generating evaluators, so callers must understand whether they want compile-time-only reasoning (`ObjectSizeOffsetVisitor`) or code synthesis (`ObjectSizeOffsetEvaluator`); `ObjectSizeOpts::Mode` changes merge semantics materially and is easy to misuse.
