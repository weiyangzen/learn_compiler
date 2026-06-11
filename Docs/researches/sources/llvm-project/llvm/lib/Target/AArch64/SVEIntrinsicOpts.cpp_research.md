# Research: sources/llvm-project/llvm/lib/Target/AArch64/SVEIntrinsicOpts.cpp

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/SVEIntrinsicOpts.cpp`
Purpose: legacy `ModulePass` that does late IR cleanup for AArch64 SVE intrinsics, mainly coalescing redundant `llvm.aarch64.sve.ptrue` calls and converting fixed-byte predicate load/store idioms into scalable predicate loads/stores. Important symbols: `isPTruePromoted`, `coalescePTrueIntrinsicCalls`, `optimizePredicateStore`, `optimizePredicateLoad`, `runOnModule`; it depends on `DominatorTreeWrapperPass`, SVE convert intrinsics, and `AArch64SVEPredPattern::{all,pow2}` from `AArch64BaseInfo.h`. Integration/risk/study notes: it only targets functions discovered via intrinsic declarations and only coalesces `SV_ALL` / `SV_POW2`; load/store rewrites require an exact `vscale_range(min,max)` with `min==max`, so many cases intentionally stay untouched.
