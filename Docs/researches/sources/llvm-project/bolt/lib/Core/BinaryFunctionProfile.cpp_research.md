# Research: sources/llvm-project/bolt/lib/Core/BinaryFunctionProfile.cpp

## Purpose
`BinaryFunctionProfile.cpp` implements `BinaryFunction` methods that clean, infer, merge, and clear execution profile data after CFG construction. It reconciles function, basic-block, branch-edge, call, and jump-table counts so downstream layout and optimization passes can reason about hotness consistently.

## Important APIs/Data Structures
- `BinaryFunction::postProcessProfile()`: main profile cleanup pass for one function.
- `BinaryFunction::mergeProfileDataInto(BinaryFunction &) const`: merges valid profile data from one function into another structurally matching function.
- `BinaryFunction::inferFallThroughCounts()`: infers missing fall-through edge counts from block counts, reported outgoing branches, conditional tail-call counts, and exception throws.
- `BinaryFunction::clearProfile()`: resets basic-block and edge counts while preserving function execution count.
- Command-line controls include `--indirect-call-promotion`/`--icp`, `--fix-func-counts`, `--fix-block-counts`, and `--infer-fall-throughs`.
- Data structures touched include `BinaryBasicBlock::ExecutionCount`, `BinaryBasicBlock::BinaryBranchInfo`, `JumpTable::Count`, `JumpTable::Counts`, and profile flags such as `PF_BRANCH`.

## Control Flow
`postProcessProfile` first discards invalid profiles by clearing block/edge profile data. If the function lacks branch-profile flags, it leaves further branch-derived processing alone. With valid branch data, it can force a nonzero function count, initializes non-entry/non-landing-pad block counts to zero when needed, and recomputes successor block counts from known branch counts.

The method then repairs old-profile artifacts where single-instruction NOP blocks have execution counts but no outgoing count. If `--fix-block-counts` is enabled, every edge count and call count annotation can raise the containing/source/destination block execution count so block counts are at least as large as observed flow through them.

If fall-through inference is enabled, `inferFallThroughCounts` walks blocks in layout order and computes unreported fall-through frequency as block execution count minus reported explicit branches, conditional tail-call taken count, and reported throw counts to landing pads. It assigns this inferred count to the fall-through successor when the block shape makes that safe.

Finally, `postProcessProfile` updates jump-table aggregate and per-entry counts by matching indirect-branch jump-table addresses to `JumpTable` objects and mapping branch-info counts to jump-table entries. Per-entry counts are only populated for ICP jump-table modes or aggressive jump-table support.

`mergeProfileDataInto` adds execution, block, edge, misprediction, and jump-table counts from a valid profile into another function with matching block and jump-table order. It marks the destination profile as fully matched.

## Dependencies
- Depends on `BinaryFunction`, `BinaryBasicBlock`, jump-table support, and target query hooks in `BinaryContext::MIB`.
- Uses call instruction `"Count"` annotations and conditional-tail-call annotations created during disassembly/CFG/profile import.
- Uses `JumpTables` support level from core command-line options and `IndirectCallPromotionType` for deciding whether jump-table profile counts need per-entry detail.
- Assumes CFG block order and successor order match when merging profile data between functions.

## Integration Points
- Called from `BinaryFunction::postProcessCFG` after CFG construction and conditional tail-call rewriting.
- Supplies corrected profile data to block layout, function ordering, call graph construction, dynamic statistics, hot/cold splitting, and jump-table splitting decisions.
- Updates jump-table profile information consumed later by `BinaryEmitter.cpp` for hot/cold jump-table placement.
- `clearProfile` is a safety path for invalid profiles, preventing downstream users from seeing stale unknown-count tags in blocks/edges.

## Risks
- Merging relies on structural equivalence via block indices and jump-table iteration order; mismatched functions would trigger assertions or corrupt counts in non-assert builds if invariants were violated.
- Inferred fall-through counts are conservative but can still be inaccurate when reported branch, throw, or conditional tail-call data is inconsistent.
- `fix-block-counts` can raise block counts based on edges or calls, which improves consistency but may hide profile import issues.
- Jump-table count propagation assumes branch-info successor order can identify table targets by labels; missing labels or split table boundaries can undercount or stop early.
- The file mixes exact measured counts and inferred counts, using `COUNT_INFERRED` to preserve that distinction for later diagnostics.

## Test/Build Signals
- Built into `LLVMBOLTCore` and linked with `BinaryFunction.cpp`.
- Tests should inspect profile post-processing results for entry/landing-pad counts, NOP block repairs, call-count block fixes, fall-through inference, conditional tail-call counts, exception landing-pad throw accounting, and jump-table per-entry counts.
- Runtime signals include stable hot/cold splitting, function ordering, call graph edge weights, and jump-table placement when valid profiles are supplied.
