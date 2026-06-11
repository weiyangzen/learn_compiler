# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonOptimizeSZextends.cpp

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonOptimizeSZextends.cpp`
- Purpose: IR pass removing redundant sign-extension work for Hexagon ABI-promoted arguments and for certain already-sign-extended intrinsics.
- Important symbols: `HexagonOptimizeSZextends`, `intrinsicAlreadySextended`, explicit support for `llvm.hexagon.A2.addh.l16.sat.ll`.
- Core logic: for `sext`-annotated non-pointer arguments, replaces direct `SExtInst` users with a freshly inserted entry-block sext from the original argument; separately recognizes `shl 16` followed by `ashr 16` around selected intrinsics and rewrites uses back to the intrinsic result.
- Dependencies: IR `Function`, `Instructions`, `IntrinsicInst`, `StackProtector`, Hexagon intrinsics.
- Integration role: target ABI clean-up before backend lowering, reducing redundant scalar IR around argument and intrinsic handling.
- Risks: comment itself is uncertain about ABI wording; the arg rewrite only touches direct `SExtInst` uses, not broader extend patterns; second transform handles a very narrow intrinsic/opcode shape and does not erase the now-dead shift pair.
- Study notes: check calling-convention lowering to confirm the ABI assumption; the pass is intentionally narrow and legacy-PM only in the visible code.
