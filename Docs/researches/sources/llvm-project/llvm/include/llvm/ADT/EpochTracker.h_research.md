# Research: sources/llvm-project/llvm/include/llvm/ADT/EpochTracker.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/EpochTracker.h`
Purpose: debug-only iterator invalidation tracking used by containers such as `DenseMap`. Important symbols are `DebugEpochBase`, nested `HandleBase`, `incrementEpoch()`, `isHandleInSync()`, and `getEpochAddress()`, with the entire mechanism compiled to near-noops when `LLVM_ENABLE_ABI_BREAKING_CHECKS` is off; it integrates as a low-overhead fail-fast layer. Risks/study notes: protection is diagnostic rather than semantic, it does not actively track handles, and behavior differs materially between ABI-breaking-check builds and normal release builds.
