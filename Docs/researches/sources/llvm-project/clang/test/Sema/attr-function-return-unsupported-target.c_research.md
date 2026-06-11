# Research: sources/llvm-project/clang/test/Sema/attr-function-return-unsupported-target.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-function-return-unsupported-target.c`
Purpose: negative target-support test for `function_return` on `s390x-linux-gnu`. Important symbols are functions `x`..`v`, all expected to produce unknown-attribute warnings regardless of argument value. Integration role: ensures unsupported targets do not partially parse or semantically accept the attribute. Study note: even invalid string values are hidden by the target-level “unknown attribute” behavior.
