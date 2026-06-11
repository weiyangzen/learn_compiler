# Research: sources/llvm-project/clang/test/OpenMP/target_uses_allocators_messages.cpp

Source group: `group-005978-dac1a9afda69`
Grouped report: `Docs/researches/groups/group-005978-dac1a9afda69_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_uses_allocators_messages.cpp`
Purpose: diagnostic coverage for `uses_allocators` syntax and semantic rules, including pre-5.2 syntax, 5.2 separator changes, predefined-vs-user allocator rules, and trait-array requirements. Important symbols are the fake allocator handles, `my_alloc`, `c_my_alloc`, `my_traits`, `aligned_traits`, and `OMP52`-guarded new syntax; dependencies are parser/sema, not runtime lowering. Integration role: preserves frontend behavior during transition from old `alloc(expr)` syntax to 5.2 `traits(expr): alloc` syntax. Risk is version-gated diagnostic churn and separator parsing regressions.
