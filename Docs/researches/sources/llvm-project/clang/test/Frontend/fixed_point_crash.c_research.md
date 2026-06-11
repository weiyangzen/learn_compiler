# Research: sources/llvm-project/clang/test/Frontend/fixed_point_crash.c

Source group: `group-005823-282577b468ae`
Grouped report: `Docs/researches/groups/group-005823-282577b468ae_research.md`

## `sources/llvm-project/clang/test/Frontend/fixed_point_crash.c`
- Purpose: regression test for prior crash scenarios involving unions and comma operators with fixed-point expressions.
- Important symbols: `union a { _Accum x; int i; }`, functions `fn1`, `fn2`, and global initializer `acc`.
- Dependencies/config: `-verify`, repeated with the experimental constant interpreter.
- Integration role: ensures sema/constant-eval paths survive union member writes and comma-expression handling, while still emitting expected warnings.
- Risks: intentionally minimal; any warning wording or constant-expression rules around comma operators could require updates.
- Study notes: this is about frontend robustness more than fixed-point arithmetic correctness.
