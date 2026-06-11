# Research: sources/llvm-project/clang/test/CoverageMapping/return.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/return.c`
Purpose: verifies gap/file/branch regions around `return` statements in straight-line code, loops, nested `if`s, and early exits. Important symbols are `func`, `func2`, `func3`; dependencies are coverage dumping and careful counter algebra in `CHECK`. Risk/study: this is a good reference for how unreachable tails and post-return residual regions are represented in Clang’s mapping model.
