# Research: sources/llvm-project/llvm/lib/CodeGen/InterleavedAccessPass.cpp

Source group: `group-006283-949bdcf704a7`
Grouped report: `Docs/researches/groups/group-006283-949bdcf704a7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/InterleavedAccessPass.cpp`
- Purpose: IR `FunctionPass`/new-PM pass that recognizes interleaved load/store patterns or explicit interleave/deinterleave intrinsics and lowers them into target-specific forms before CodeGen.
- Important symbols: `InterleavedAccessImpl` contains the transformation logic; `LowerInterleavedAccesses` is the global enable flag; helpers include `isDeInterleaveMask`, `isReInterleaveMask`, `getMask`, `getGapMask`, `tryReplaceExtracts`, and `replaceBinOpShuffles`.
- Key logic: `lowerInterleavedLoad()` validates load users as shuffle/extract/binop-shuffle patterns, optionally rewrites extracts/binops, derives factor/indices/masks, and calls `TargetLowering::lowerInterleavedLoad`; `lowerInterleavedStore()` similarly lowers shuffle-fed stores; intrinsic-specific paths handle `masked_*`/`vp_*` plus explicit interleave/deinterleave intrinsics.
- Dependencies: uses `DominatorTree`, `TargetLowering`, vector IR classes, `PatternMatch`, and interleave helpers from `llvm/CodeGen/InterleavedAccess.h`.
- Integration role: bridges IR shuffle patterns to backend-specific idioms that are hard to reconstruct from SelectionDAG/MIR alone; preserves CFG only.
- Risks: limited to fixed vectors in these paths, depends heavily on exact shuffle-mask recognition and dominance when rewriting extracts; `lowerInterleaveIntrinsic()` explicitly bails on gap-mask interleave-intrinsic lowering after possible prior IR edits.
- Study notes: `getMask()` is central for masked/vp support. It normalizes wide interleaved masks into per-lane masks plus a `GapMask` that encodes skipped fields, which then informs target lowering.
