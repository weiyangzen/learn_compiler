# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_aligned_messages.cpp

Source group: `group-005964-899cb87091d6`
Grouped report: `Docs/researches/groups/group-005964-899cb87091d6_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_aligned_messages.cpp`
- Purpose: negative and warning coverage for `aligned(...)` on `target teams distribute simd`, including colon parsing, type validation, and integral-constant-expression rules for alignment values.
- Important configuration: C++11-only test (`-x c++ -std=c++11`) under both `-fopenmp` and `-fopenmp-simd`; uses `-verify` and many inline notes to pin dependent-diagnostic behavior.
- Important symbols: `struct B` with static member `ib` and `constexpr bfoo()`, namespace object `X::x`, globals `z`, `C1`, `C2`, templates `test_template`, `test_warn`, and `foomain`, plus crafted types `S1`..`S5` and threadprivate `h`.
- Dependencies/integration: exercises parsing ambiguities between OpenMP clause colons and C++ scope resolution (`B::ib:B:bfoo()`, `z:B:bfoo()`), plus semantic checks that aligned operands are pointers/arrays/references and alignments are strictly positive integral constant expressions, preferably powers of two.
- Risks covered: nested-name-specifier parsing confusion, non-pointer operands, alignment expressions of wrong type, non-constant reference-based alignments (`f:j`), non-power-of-two warnings, zero/negative template-derived alignments, and dependent-type instantiation paths.
- Study notes: this file is useful for understanding how OpenMP clause parsing interacts with C++ name lookup and template instantiation. The comments like `FIXME: Should argc really be a pointer?` show intentional edge probing around dependent types rather than a pure spec example set.
