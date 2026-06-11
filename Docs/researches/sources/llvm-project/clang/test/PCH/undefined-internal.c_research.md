# Research: sources/llvm-project/clang/test/PCH/undefined-internal.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/undefined-internal.c`
Purpose: checks that a static function declared in the PCH but never defined is still diagnosed when used, even though another static (`g`) is defined later in the consuming source. `h()` calls both `f()` and `g()`, so only `f` should get the undefined-internal-linkage warning/note. Risk is stale or dropped “used but undefined” bookkeeping.
