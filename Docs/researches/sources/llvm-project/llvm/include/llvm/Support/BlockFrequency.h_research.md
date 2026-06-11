# Research: sources/llvm-project/llvm/include/llvm/Support/BlockFrequency.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/BlockFrequency.h`
Wraps 64-bit block execution frequencies with saturating arithmetic and multiplication/division by `BranchProbability`. Important symbols are `BlockFrequency`, `max()`, arithmetic operators, `mul(uint64_t)`, and printing helpers; it depends on `BranchProbability` and debug streams. Risk is semantic, not structural: `operator>>=` asserts nonzero despite default construction yielding zero, so callers must respect the “frequency can never be 0 by design” convention when shifting.
