# Research: sources/llvm-project/clang/test/SemaCXX/warn-constant-evaluated-constexpr.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-constant-evaluated-constexpr.cpp`
Purpose: warns when `std::is_constant_evaluated()` / `__builtin_is_constant_evaluated()` appears in `if constexpr`, where the answer is manifestly always true. Important symbols are local `std::is_constant_evaluated` shim and `fn1`-`fn5` versus `nowarn1`/`nowarn2`. Integration role: constexpr-specific diagnostic refinement. Study note: ordinary `if` inside constexpr functions is intentionally not warned.
