# Research: sources/llvm-project/bolt/lib/Passes/FrameAnalysis.cpp

## Purpose
`FrameAnalysis.cpp` implements the analysis that recovers stack-frame accesses and stack-argument access behavior for BOLT frame optimization. It annotates instructions with frame-index entries, propagates stack-argument usage through the call graph, and tracks functions that require conservative alignment or contain stack-address escapes/arithmetic.

## Important APIs/Data Structures
- `FrameAnalysis` owns `ArgAccessesVector`, `FIEVector`, `ArgsTouchedMap`, `FunctionsRequireAlignment`, `FunctionsWithStackArithmetic`, `AnalyzedFunctions`, and SPT cache state.
- `FrameAccessAnalysis` is a local helper that combines stack pointer tracking, CFI state, and target stack-access decoding.
- `FrameIndexEntry` records load/store flags, register/immediate source, stack offset, size, stack pointer register, and simplicity.
- `ArgAccesses` and `ArgInStackAccess` describe callee stack-argument accesses.
- Public methods include `addArgAccessesFor`, `addArgInStackAccessFor`, `addFIEFor`, `getArgAccessesFor`, `getFIEFor`, `restoreFrameIndex`, `computeArgsAccessed`, `traverseCG`, and `printStats`.

## Control Flow
Construction optionally precomputes `StackPointerTracking` in parallel, traverses the call graph to compute stack arguments touched by callees, then scans every eligible function to restore frame-index annotations. `FrameAccessAnalysis::doNext` updates SP/FP state from SPT, interprets CFI instructions, detects stack-address escapes, and decodes stack accesses into canonical frame offsets. `computeArgsAccessed` records positive offsets as caller-frame argument accesses and annotates call instructions based on callee summaries. `restoreFrameIndex` annotates valid stack accesses with `FrameAccessEntry` indices.

## Dependencies
The file depends on `BinaryFunctionCallGraph`, `CallGraphWalker`, `StackPointerTracking`, `MCPlusBuilder` stack and CFI decoding, `MCCFIInstruction`, `ParallelUtilities`, LLVM timers, and command-line options controlling function filters and experimental shrink wrapping.

## Integration Points
`FrameOptimizerPass` consumes `FrameAnalysis` to remove redundant frame loads/stores and drive shrink wrapping. The analysis writes instruction annotations that later stack analyses and transformations read. It also exposes conservative flags for functions that cannot be optimized safely.

## Risks
- Correctness relies on accurate stack pointer tracking and CFI interpretation across layout order.
- Escaped stack addresses force conservative behavior unless experimental shrink wrapping is enabled.
- Unknown control flow and non-simple/no-CFG functions are treated conservatively.
- Annotation indices point into analysis-owned vectors, so consumers must use them while the `FrameAnalysis` object remains alive.
- File-based function filtering is loaded lazily and mutates option state.

## Test/Build Signals
Tests should cover SP-relative and FP-relative accesses, CFI CFA changes, remember/restore CFI state, escaped stack addresses, indirect calls, unknown callees, tail-call propagation, call-graph propagation of argument accesses, annotation cleanup, and threaded SPT precomputation. Build coverage is through `LLVMBOLTPasses`.
