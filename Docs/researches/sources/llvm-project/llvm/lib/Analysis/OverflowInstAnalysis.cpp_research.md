# Research: sources/llvm-project/llvm/lib/Analysis/OverflowInstAnalysis.cpp

Source group: `group-006259-c119277c971c`
Grouped report: `Docs/researches/groups/group-006259-c119277c971c_research.md`

## `sources/llvm-project/llvm/lib/Analysis/OverflowInstAnalysis.cpp`
- Purpose: pattern-match overflow-check idioms around multiply-with-overflow intrinsics.
- Important symbols/config: `isCheckForZeroAndMulWithOverflow(Value *Op0, Value *Op1, bool IsAnd, Use *&Y)` and its simpler overload.
- Dependencies: `OverflowInstAnalysis.h`, `Instructions.h`, `PatternMatch.h`; matches `icmp` against zero, `extractvalue` index `1`, and `llvm.[us]mul.with.overflow`.
- Integration role: recognizes canonical forms like `X != 0 && overflow(smul/umul(X, Y))` or the De Morgan equivalent for OR with a negated overflow bit, then returns the `Use` for the other multiplicand.
- Risks/study notes: very shape-sensitive. It only accepts overflow-bit extraction at index 1 and direct intrinsic structure, so algebraically equivalent but differently formed IR will miss. Useful when studying canonicalization expectations for overflow folding.
