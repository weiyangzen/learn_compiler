# Research: sources/llvm-project/llvm/lib/Analysis/MemoryBuiltins.cpp

Source group: `group-006257-c04a7c5498c2`
Grouped report: `Docs/researches/groups/group-006257-c04a7c5498c2_research.md`

## `sources/llvm-project/llvm/lib/Analysis/MemoryBuiltins.cpp`
- Purpose: Centralizes recognition of allocation/free/reallocation routines and object-size reasoning, including both constant evaluation and IR-based dynamic expansion.
- Important symbols/configuration: `AllocationFnData`/`FreeFnData`, `AllocFnsTy`, `MallocFamily`, `getAllocationData*`, `getAllocSize`, `getAllocationFamily`, `getFreedOperand`, `getObjectSize`, `getBaseObjectSize`, `lowerObjectSizeCall`, `ObjectSizeOffsetVisitor`, `ObjectSizeOffsetEvaluator`, `ObjectSizeOffsetVisitorMaxVisitInstructions`.
- Dependencies: Heavy use of `TargetLibraryInfo`, function attributes (`AllocSize`, `AllocKind`, `AllocAlign`), `DataLayout`, `AliasAnalysis`, `ValueTracking`, `TargetFolder`, and IR building utilities.
- Integration role: Supplies reusable predicates (`isAllocationFn`, `isAllocLikeFn`, `isReallocLikeFn`), extracts allocation sizes/families/initial values, computes object bounds for optimizations, and lowers `llvm.objectsize` intrinsics either to constants or synthesized IR.
- Risks: Precision depends on large hardcoded `LibFunc` tables plus exact prototype checks. Many paths conservatively return unknown on overflow, dynamic arguments, scalable types, alias ambiguity, or visitation limits. `isMallocOrCallocLikeFn` is explicitly noted as behavior/name mismatched. The evaluator inserts temporary IR and assumptions, then must clean them up carefully on failure.
- Study notes: Separate the file mentally into three parts: allocation/free classification, constant object-size reasoning (`ObjectSizeOffsetVisitor`), and dynamic lowering (`ObjectSizeOffsetEvaluator`). The visitor’s `findLoadOffsetRange()` is a notable special case: it can reason backward through stores and `posix_memalign` under AA and dominance conditions.
