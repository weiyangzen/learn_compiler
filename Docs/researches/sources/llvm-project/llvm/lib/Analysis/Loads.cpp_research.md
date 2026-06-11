# Research: sources/llvm-project/llvm/lib/Analysis/Loads.cpp

Source group: `group-006255-844e6d873805`
Grouped report: `Docs/researches/groups/group-006255-844e6d873805_research.md`

## `sources/llvm-project/llvm/lib/Analysis/Loads.cpp`
- Purpose: Provides local load/store reasoning utilities: dereferenceability/alignment proofs, speculative-load safety, available-load forwarding, loop read-only checks, and pointer-expression decomposition.
- Important symbols/configuration: Core APIs include `isDereferenceableAndAlignedPointer`, `isSafeToLoadUnconditionally`, `FindAvailableLoadedValue`, `findAvailablePtrLoadStore`, `isDereferenceableAndAlignedInLoop`, `canReplacePointersIfEqual`, and `decomposeLinearExpression`. Hidden CLI flag `-available-load-scan-limit` controls backward scan depth for available-load discovery.
- Dependencies: `AliasAnalysis`, `AssumptionCache` retained knowledge, `LoopAccessAnalysis`, `LoopInfo`, `ScalarEvolution`, `MemoryBuiltins`, `ValueTracking`, `TargetLibraryInfo`, `GCRelocateInst`, SCEV predicates/loop guards.
- Integration role: Shared low-level analysis helpers used by optimizations such as jump threading, load CSE/forwarding, speculation, loop transforms, and pointer simplification.
- Risks: Many routines are heuristic/recursive with depth limits; negative/unknown/scalable offsets or sizes quickly force bailout. Speculation is suppressed for atomic/volatile/sanitized contexts. Available-load forwarding without AA falls back to limited same-base/non-overlap reasoning.
- Study notes: The code distinguishes “provably dereferenceable now” from “safe due to prior local access” and treats assumptions, object-size facts, loop SCEV facts, and known alignment as separate proof sources.
