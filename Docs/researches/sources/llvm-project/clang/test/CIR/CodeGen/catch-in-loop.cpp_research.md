# Research: sources/llvm-project/clang/test/CIR/CodeGen/catch-in-loop.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/catch-in-loop.cpp`
- Purpose: regression test for try/catch flattening inside a `do-while` loop with a conditional return in the catch block.
- Important symbols/config: `test_catch_in_loop`, `std::bad_alloc`, `may_throw`, `check`; comments mention prior assertion in `flattenCatchHandler`.
- Dependencies/integration: validates CIR exception constructs (`cir.try`, `cir.begin_catch`, `cir.cleanup.scope`, `cir.end_catch`) and LLVM landingpad / `__cxa_begin_catch` / `__cxa_end_catch`.
- Risks/study notes: control-flow shape is the key here, not payload types. Good for studying how nested conditionals inside handlers must still allow structured end-catch lowering.
