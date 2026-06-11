# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64O0PreLegalizerCombiner.cpp

Source group: `group-006424-2334740c3d86`
Grouped report: `Docs/researches/groups/group-006424-2334740c3d86_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64O0PreLegalizerCombiner.cpp`

Purpose: `-O0` pre-legalizer combiner for AArch64 GlobalISel. It runs simple tablegen-driven combines plus a small amount of memop handling before legalization, with compile-time kept intentionally low.

Important symbols/configuration:
- `AArch64O0PreLegalizerCombinerImpl : public Combiner`.
- Generated matcher integration via `AArch64GenO0PreLegalizeGICombiner.inc`.
- `tryCombineAll(...)` first delegates to generated rules, then handles:
  - `G_MEMCPY_INLINE` via `Helper.tryEmitMemcpyInline`
  - `G_MEMCPY` / `G_MEMMOVE` / `G_MEMSET` via `Helper.tryCombineMemCpyFamily`
  - `G_MEMSET` fallback to `AArch64GISelUtils::tryEmitBZero`
- `runCombiner(...)` builds `CombinerInfo` with:
  - `AllowIllegalOps=true`
  - `ShouldLegalizeIllegal=false`
  - `EnableOpt=false`
  - `MaxIterations=1`

Dependencies:
- `Combiner`, `CombinerHelper`, generated GI combiner tables.
- `LibcallLoweringInfo` for `bzero`/memop decisions.
- Pass-manager glue for legacy and new PM.

Integration role:
- Sits before legalization only for `-O0` flow.
- Acts as a cheap canonicalization/inlining stage so legalization and later selection see simpler memop forms without paying full optimization cost.

Risks:
- Designed to be intentionally shallow; optimization opportunities are knowingly left on the table.
- Memop inlining thresholds are hardcoded (`MaxLen = 32`), so behavior is policy-sensitive.
- Generated rules live outside this file; behavior depends heavily on the included `.inc`.

Study notes:
- Compare with the non-`O0` pre-legalizer combiner to see what analyses and profitability logic are intentionally omitted here.
- The interesting hand-written logic is almost entirely about memory intrinsic lowering.
