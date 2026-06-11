# Research: sources/llvm-project/clang/test/Analysis/engine/replay-without-inlining.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/engine/replay-without-inlining.c`
- Purpose: verifies analyzer replay path when a timed-out/inlined path must be re-executed without inlining.
- Important symbols: packet-like structs `Hdr`, `Hdr2`, `Info`, `IB`; helpers `gb`, `getID`, `getH`, `readILBM`, `bitmapImageRepFromIFF`.
- Integration/risk notes: `pic.usedtobeundef.w` is initialized before complex/inlined parsing; final read must not warn as undefined after fallback analysis.
