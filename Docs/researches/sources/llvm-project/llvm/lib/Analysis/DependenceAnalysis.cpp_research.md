# Research: sources/llvm-project/llvm/lib/Analysis/DependenceAnalysis.cpp

Source group: `group-006252-77ffdf067254`
Grouped report: `Docs/researches/groups/group-006252-77ffdf067254_research.md`

## `sources/llvm-project/llvm/lib/Analysis/DependenceAnalysis.cpp`
- Purpose: main memory dependence analyzer for loads/stores, implementing ZIV/SIV/RDIV/MIV tests with SCEV-based reasoning and optional delinearization.
- Key symbols/configuration:
  - CLI knobs: `-da-delinearize`, `-da-disable-delinearization-checks`, `-da-miv-max-level-threshold`, `-da-enable-dependence-test=...`.
  - Core classes: `DependenceInfo`, `Dependence`, `FullDependence`.
  - Test routines: `testZIV`, `strongSIVtest`, `weakCrossingSIVtest`, `weakZero*`, `exactSIVtest`, `exactRDIVtest`, `gcdMIVtest`, `banerjeeMIVtest`.
  - `OverflowSafeSignedAPInt` is a local utility for signed-overflow-safe APInt arithmetic.
- Dependencies/integration:
  - Consumes `AAResults`, `ScalarEvolution`, `LoopInfo`, delinearization helpers, and value-tracking.
  - Supports both new PM analysis and legacy wrapper pass; printer pass dumps pairwise dependences.
- Important behavior:
  - Early exits to “confused”/conservative dependence when aliasing, size precision, pointer bases, loop invariance, or arithmetic properties are insufficient.
  - Can add runtime SCEV predicates when `UnderRuntimeAssumptions` is allowed.
  - Supports “SameSD” loop matching for equal-depth/equal-trip-count sibling loops, but only keeps it for ZIV/SIV/RDIV cases.
  - Delinearization can split one linearized access into multiple subscript pairs, then rerun simpler dependence tests.
- Risks/study notes:
  - Banerjee MIV is disabled by default due acknowledged correctness issues.
  - Many tests require `nsw`/affine addrecs; otherwise subscripts become nonlinear or confused.
  - `depends()` only handles unordered loads/stores; calls, atomics, volatiles, mixed sizes, or imprecise aliasing fall back conservatively.
  - Direction normalization reverses edges/results when leftmost non-`=` direction is `>`.
