# Research: sources/llvm-project/bolt/lib/Passes/IndirectCallPromotion.cpp

## Purpose

`IndirectCallPromotion.cpp` implements BOLT's x86-only indirect call promotion pass. It rewrites hot indirect calls and indirect jump-table dispatches into explicit target tests followed by direct calls/jumps for the most profitable observed targets. The pass is profile-driven: it consumes indirect call annotations, jump-table branch information, optional memory access profiles, misprediction counts, execution thresholds, and top-callsite filtering to decide which callsites and targets deserve promotion.

## Important APIs/Data Structures

The pass is implemented through `IndirectCallPromotion` methods. `Callsite` records a source location, target location, mispredict count, branch count, and jump-table indices. `SymTargetsType` is a vector of promoted target symbols plus optional jump-table indices. `JumpTableInfoType` carries memory-profile-derived hot jump-table index/count pairs. `MethodInfoType` carries vtable symbols/addends and method-fetch instructions used for virtual-call load elimination.

Important methods include `getCallTargets`, `maybeGetHotJumpTableTargets`, `findCallTargetSymbols`, `maybeGetVtableSyms`, `rewriteCall`, `fixCFG`, `canPromoteCallsite`, `printCallsiteInfo`, and `runOnFunctions`. The pass depends heavily on `BinaryFunction`, `BinaryBasicBlock`, `MCInst`, `JumpTable`, `MemoryAccessProfile`, `IndirectCallSiteProfile`, `DataflowInfoManager`, and `MCPlusBuilder`.

Command-line options tune thresholds and mode: `opts::ICP`, per-kind total and remaining percentage thresholds, mispredict thresholds, `indirect-call-promotion-topn`, call/jump-table top-N overrides, `icp-eliminate-loads`, `icp-top-callsites`, `icp-funcs`, `icp-old-code-sequence`, `icp-jump-tables-targets`, and `icp-inline`.

## Control Flow

`runOnFunctions` exits if ICP is disabled and aborts on non-x86 targets. It selects whether to optimize calls, jump tables, or both from `opts::ICP`. When jump-table optimization is enabled, it builds a `BinaryFunctionCallGraph` and `RegAnalysis` for liveness/dataflow support.

If `icp-top-callsites` is nonzero, the pass first scans optimized functions to collect indirect callsites, counts their dynamic frequency, sorts them by hotness, annotates selected instructions with `DoICP`, and restricts the function set to those containing selected sites. It then walks non-cold blocks of each selected function and inspects every instruction. Direct calls are skipped; jump tables and indirect-call-profile-annotated calls become candidates.

For each candidate, `getCallTargets` gathers targets. For jump tables, it maps jump-table entries to basic blocks and branch-info counts, merges duplicate targets with multiple indices, sorts by branch count, index count, mispredicts, and address, then drops unresolved non-symbol targets. For ordinary indirect calls, it reads the `CallProfile` annotation.

`canPromoteCallsite` applies execution-count, top-N, top-callsite, total-frequency, remaining-frequency, misprediction, inline-eligibility, and function-name filters. For jump tables that initially fail thresholds, `findCallTargetSymbols` can re-evaluate target selection using `maybeGetHotJumpTableTargets`, which reads `MemoryAccessProfile` on the jump-table target-load instruction to identify hot indices.

Once selected targets are resolved, `maybeGetVtableSyms` optionally uses memory profiles around virtual method fetches to find vtable symbols and remove method loads. The pass asks `MCPlusBuilder` to generate either `jumpTablePromotion` or `indirectCallPromotion` code. `rewriteCall` splits/moves instructions, erases promoted method-fetch instructions, replaces the original indirect operation with the first generated block, and creates additional basic blocks. `fixCFG` then scales branch counts, reconnects successors, creates merge-block behavior for non-tail calls, adjusts jump-table successor counts, inserts new blocks into the function, and validates the CFG.

## Dependencies

This file includes `IndirectCallPromotion.h`, `BinaryFunctionCallGraph.h`, `DataflowInfoManager.h`, `Inliner.h`, LLVM STL extras, command-line support, and `<iterator>`. It relies on `MCPlusBuilder` target hooks for recognizing calls/jumps, analyzing indirect branches and virtual method calls, generating promoted code, manipulating annotations, and reading jump-table metadata. It also depends on BOLT profile annotations: `CallProfile`, `MemoryAccessProfile`, `JTIndexReg`, and `DoICP`.

## Integration Points

The pass integrates with BOLT's binary IR by modifying `BinaryFunction` CFGs and marking modified functions. It shares inlining eligibility through `getInliningInfo` when `icp-inline` is used. It uses `DataflowInfoManager` liveness to avoid clobbering flags around jump-table promotion. It updates statistics printed through `BC.outs()` and, in non-debug builds, simply returns success; in debug builds it verifies profile consistency with `verifyProfile`.

## Risks

Promotion correctness depends on profile fidelity and target symbol resolution. Jump-table handling is especially sensitive to stale memory profile data, unsupported PIC/default patterns, bogus indices, and flags-register liveness. CFG repair is complex: counts are scaled, merge blocks are reordered, successors move between old and new blocks, and tail calls/jump tables use distinct layouts. Load elimination can be unsafe if virtual method-call analysis or vtable lookup is imprecise, so the code bails out aggressively. The pass exits for non-x86 targets.

## Test/Build Signals

Useful test signals are BOLT info lines for total indirect callsites, jump-table callsites, total calls, optimized indirect calls, method-load elimination candidates, optimized indirect branches, and hot-index usage. Debug builds add `verifyProfile` warnings when a positive edge count connects zero-count blocks. Build coverage must include x86, because `runOnFunctions` hard-errors on other architectures. Tests should exercise direct-call skipping, top-callsite filtering, memory-profile jump-table index selection, vtable load elimination, tail-call promotion, and CFG validation after insertion.

