# Research: sources/llvm-project/clang/include/clang/CIR/MissingFeatures.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/MissingFeatures.h`
Purpose: explicit compile-time checklist of CIR features not yet implemented. Important symbols: dozens of `static bool` feature flags, all returning `false`, grouped by area (globals, loads/stores, calls, CXXABI, atomics, vector/scalable types, future ops/attrs, etc.). Dependencies: none beyond namespace. Integration role: intended as guard points in code so flipping a feature to `true` forces compilation failures at all guarded call sites. Risks/study notes: this is process infrastructure, not runtime behavior; its value depends on disciplined use. Some flags correspond to visible types/passes in this subset (`dataMemberType`, `methodType`, `vectorType`, `cxxABI`), signaling active gaps between IR surface and lowering support.
