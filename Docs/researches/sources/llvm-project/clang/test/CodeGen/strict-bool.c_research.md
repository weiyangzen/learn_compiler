# Research: sources/llvm-project/clang/test/CodeGen/strict-bool.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/strict-bool.c`
Purpose: verifies bool load semantics under `-load-bool-from-mem={strict,truncate,nonzero}` and with UBSan. `foo` and `bar` cover `_Bool` and `unsigned _BitInt(1)` field loads, while `vec` checks vector-bool lowering to `<... x i1>`. Risk is attaching invalid `!range` metadata, folding to the wrong mask/compare behavior, or conflicting with sanitizer checks.
