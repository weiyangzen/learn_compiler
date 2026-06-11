# Research: sources/llvm-project/clang/test/CodeGen/attr-callback.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-callback.c`
Purpose: verifies lowering of the `callback` attribute into LLVM `!callback` metadata with positional and placeholder (`__`) forms. Important symbols are `no_args`, `args_1`, `args_2a/b`, `args_3a/b`, and metadata nodes `cid0`-`cid3`. Integration role is frontend-to-LLVM contract metadata for callback-aware optimizations/analysis; risk is wrong argument-index encoding or inconsistent named-vs-positional attribute parsing.
