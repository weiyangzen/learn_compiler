# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoopIdiomRecognition.cpp

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoopIdiomRecognition.cpp`
- Purpose: Hexagon-specific loop idiom recognizer for two families: memcpy/memmove-like strided copy loops and polynomial-multiply idioms that can become `llvm.hexagon.M4.pmpyw`.
- Important symbols/config: many hidden knobs such as `disable-memcpy-idiom`, `disable-memmove-idiom`, runtime/compile-time thresholds, `only-nonnested-memmove-idiom`, `disable-hexagon-volatile-memcpy`, and `hlir-simplify-limit`.
- Structure: `HexagonLoopIdiomRecognize` is the main engine; `HexagonLoopIdiomRecognizeLegacyPass` wraps the legacy PM; `HexagonLoopIdiomRecognitionPass::run` is the new PM entry. The large nested `Simplifier` clones instruction trees and applies local rewrite rules to normalize select/bitop/shift idioms before matching.
- Polynomial multiply path: `PolynomialMultiplyRecognize` detects left- or right-shift select/xor recurrence forms, optionally promotes types to 32-bit, can convert right-shift loops into left-shift equivalents, computes inverse polynomials with `getInverseMxN`, and emits `hexagon_M4_pmpyw` intrinsic calls.
- Memcpy/memmove path: `isLegalStore`, `collectStores`, `processCopyingStore`, `mayLoopAccessLocation`, and `coverLoop` analyze simple strided load-store loops with SCEV, AA, dominance, TLI, and preheader insertion; runtime overlap checks can split preheaders and build conditional memmove/volatile runtime calls.
- Dependencies: AA, LoopInfo, ScalarEvolution, DominatorTree, TargetLibraryInfo, PatternMatch, IRBuilder, intrinsics/runtime libcalls, and loop canonicalization (`LoopSimplify`, `LCSSA`).
- Integration role: target-aware IR loop canonicalization/strength reduction pass that substitutes backend-favorable intrinsics or library calls before instruction selection.
- Risks: transformation legality relies on subtle SCEV/AA/dominance facts; `recognize()` comments admit pre-scan may mutate loops before full proof; right-shift canonicalization/promotion is intricate; memmove runtime block surgery updates dominators manually and is fragile if CFG invariants change.
- Study notes: this file is the densest in the group; trace one path at a time: `recognize()` for pmpy, then `processCopyingStore()` for memcpy/memmove. The simplifier rules are essential to understanding why pattern matching succeeds.
