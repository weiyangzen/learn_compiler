# Research: sources/llvm-project/clang/test/Analysis/new-ctor-symbolic.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/new-ctor-symbolic.cpp`
Purpose: checks symbolic user-defined `operator new` returning an offset into a static buffer, with liveness of the conjured index symbol. Important symbols are `S::buffer`, `conjure`, `clang_analyzer_warnOnDeadSymbol`, and `buffer + i`; integration role is ensuring temporary symbols created inside allocator bodies survive until the whole new-expression is resolved. Study note: the final `SYMBOL DEAD` warning is intentional proof that liveness ends only after use.
