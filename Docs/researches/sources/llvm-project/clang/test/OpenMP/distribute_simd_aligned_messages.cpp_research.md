# Research: sources/llvm-project/clang/test/OpenMP/distribute_simd_aligned_messages.cpp

Source group: `group-005863-e8440cdcb045`
Grouped report: `Docs/researches/groups/group-005863-e8440cdcb045_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_aligned_messages.cpp`
- Purpose: diagnostic coverage for `aligned(...)` on `distribute simd`, including tricky parser cases around `:` vs `::`.
- Important symbols: `struct B` with `static int ib[20]` and `constexpr bfoo()`, namespace `X::x`, globals `z`, `C1`, `C2`, templates `test_template`, `test_warn`, `foomain`, and helper types `S1`-`S5` plus `threadprivate(h)`.
- Coverage: clause syntax, nested-name-specifier ambiguity (`B::ib:B:bfoo()`), pointer/array/reference-to-pointer requirement, alignment-expression ICE/type rules, non-positive alignment values, non-power-of-two warnings, invalid non-value references, and dependent template cases.
- Important integration detail: `foomain<I,C>` is instantiated with `I = int*`, so `e` and `g` become pointers and the “valid” dependent `aligned(e, g)` case is meaningful only after instantiation.
- Risks: the file contains a `FIXME` about whether one parser diagnostic should instead treat `argc` as pointer-derived; that signals known parser ambiguity and possible future churn.
- Study notes: this is the best file in the set for learning how Clang disambiguates OpenMP clause colons from C++ scope resolution and how aligned-clause type requirements are enforced.
