# Research: sources/llvm-project/bolt/include/bolt/Passes/FrameAnalysis.h

## Purpose
Defines stack-frame access analysis used to identify frame-indexed loads/stores, caller stack argument accesses, alignment requirements, and stack arithmetic limitations. It supplies metadata for frame optimization, shrink wrapping, and stack dataflow analyses.

## Important APIs/Data Structures
`FrameIndexEntry` records load/store kind, source/destination register or immediate, CFA-relative stack offset, access size, simplicity, and stack-pointer register. `ArgInStackAccess` and `ArgAccesses` describe callee access to caller stack arguments. `FrameAnalysis` owns analyzed-function sets, alignment/stack-arithmetic sets, annotation backing vectors, and per-function `StackPointerTracking` caches.

## Control Flow
Construction takes `BinaryContext` and a call graph. The analysis traverses the call graph, computes stack-argument access summaries bottom-up, restores frame indexes for load/store instructions, attaches MC annotations, and exposes query methods such as `getFIEFor()` and `getArgAccessesFor()`.

## Dependencies
Depends on BOLT binary CFG/call graph structures, `StackPointerTracking`, instruction semantics from `MCPlusBuilder`, and MC annotation storage. It also relies on DWARF CFA concepts for stable stack offset interpretation.

## Integration Points
Primary consumer is `FrameOptimizerPass`; shrink wrapping, stack available expressions, stack reaching uses, and stack allocation analysis also use frame metadata. `DataflowInfoManager` can pass a `FrameAnalysis` pointer to stack analyses.

## Risks
If stack arithmetic or non-simple frame accesses are misclassified, later optimizations can delete or move memory operations unsafely. Annotation lifetime is managed by `cleanAnnotations()` and the destructor, so references must not outlive the analysis.

## Test/Build Signals
Signals include successful `hasFrameInfo()` for analyzable functions, accurate `FrameIndexEntry` annotations on stack loads/stores, alignment requirements propagated through callees, and optimizer stats showing skipped functions when frame recovery fails.
