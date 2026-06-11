# Research: sources/llvm-project/llvm/lib/Analysis/Lint.cpp

Source group: `group-006255-844e6d873805`
Grouped report: `Docs/researches/groups/group-006255-844e6d873805_research.md`

## `sources/llvm-project/llvm/lib/Analysis/Lint.cpp`
- Purpose: Static checker for obvious UB/suspicious LLVM IR patterns, meant as a lightweight diagnostic pass rather than a verifier.
- Important symbols/configuration: `Lint` is an `InstVisitor`; `Check` macro reports and early-returns per check site; `visitMemoryReference()` centralizes null/undef/text/readonly/bounds/alignment checks; `findValue()` peels casts/loads/phis/extractvalue/constant folds to find more informative underlying values. `LintPass::run()` prints accumulated diagnostics to `dbgs()` and can abort via `AbortOnError`.
- Dependencies: Alias analysis stack (`AAManager`, `BasicAA`, `ScopedNoAliasAA`, `TypeBasedAA`), `AssumptionAnalysis`, `DominatorTreeAnalysis`, `TargetLibraryAnalysis`, `Loads` helpers, `ValueTracking`, constant folding/simplification.
- Integration role: Optional IR sanity checker for functions/modules, available both as a pass and through `lintFunction`/`lintModule`.
- Risks: Deliberately path-insensitive; warns about dead-code UB too. Some alias-based checks are approximate, especially `noalias` argument interactions. Diagnostics mix “Undefined behavior”, “Undefined result”, “Unusual”, and “Pessimization”, so consumers need to interpret severity.
- Study notes: The pass intentionally overlaps with instcombine-style UB exposure; it tries to stay useful on unoptimized IR by looking through no-op casts, available loads, PHI constants, and simplifications.
