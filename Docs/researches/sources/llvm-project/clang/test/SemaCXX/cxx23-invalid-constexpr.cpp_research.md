# Research: sources/llvm-project/clang/test/SemaCXX/cxx23-invalid-constexpr.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx23-invalid-constexpr.cpp`
Purpose: covers P2448R2’s relaxed rule that a `constexpr` function may exist even if some executions can never be constant-evaluated, while still rejecting constexpr uses that actually take those paths. Important symbols are deliberately bad constexpr bodies (`2.0 / 0.0`, non-literal returns, non-constexpr member subobjects) and wrapper structs testing defaulted special members/`operator==`. Integration role is constant-evaluation and declaration-validity coverage; study which errors move from declaration time to use time.
