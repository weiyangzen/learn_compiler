# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StackAddrEscapeChecker.cpp

Source group: `group-004996-5b37fecc518f`
Grouped report: `Docs/researches/groups/group-004996-5b37fecc518f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StackAddrEscapeChecker.cpp`
- Purpose: detects stack-address escape bugs: returning pointers/references to stack storage, storing stack addresses into globals/caller-visible memory, and capturing stack objects in asynchronously executed blocks.
- Important symbols: checker family `StackAddrEscapeChecker` with two frontends (`StackAddrEscape`, `StackAddrAsyncEscape`); bug types `StackLeak`, `ReturnStack`, `CapturedStackAsync`; major helpers include `genName()`, `FindEscapingStackRegions()`, `checkAsyncExecutedBlockCaptures()`, and the end-function binding scan callback.
- Dependencies: uses rich region taxonomy (`VarRegion`, `AllocaRegion`, `BlockDataRegion`, `CXXTempObjectRegion`, `CXXLifetimeExtendedObjectRegion`, globals/stack spaces), store iteration, reachable-symbol scanning, and ExprEngine cleanup-node tagging.
- Integration role: combines path-sensitive return checking (`PreStmt<ReturnStmt>`), async API checking (`PreCall` for `dispatch_async`/`dispatch_after`), and post-frame store inspection (`EndFunction`) to catch multiple stack escape channels.
- Risks: large heuristic surface. It deliberately suppresses some cases such as copied blocks, returned record-by-value constructions, captured semaphores, `alloca` referrers, and opaque-call invalidated symbols to reduce false positives. Those suppressions also create blind spots.
- Study notes: this file is effectively three checkers in one. The return-path leak scan and the end-function binding scan solve different problems and should be studied separately.
