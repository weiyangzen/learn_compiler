# Research: sources/llvm-project/clang/test/Analysis/nullability.c

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/nullability.c`
Purpose: mixed nullability/contract test covering arity mismatch crashers, `returns_nonnull`, and propagation of non-null return assumptions. Important symbols are function/block pointers with wrong arity, multiple `returns_nonnull` functions, and `produce_nonnull_ptr`; integration role is both frontend-warning coexistence and analyzer contract checking. Risks/study notes: comments call out false positives, especially failure to trust `produce_nonnull_ptr` strongly enough.
