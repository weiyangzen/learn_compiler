# Research: sources/llvm-project/clang/test/OpenMP/teams_generic_loop_messages.cpp

Source group: `group-006015-29b73d19ff52`
Grouped report: `Docs/researches/groups/group-006015-29b73d19ff52_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_generic_loop_messages.cpp`
- Purpose: semantic diagnostics test for invalid `#pragma omp teams loop` usage, checked with `-verify` under `-fopenmp`.
- Configuration surface: single TU compiled for `x86_64-pc-linux-gnu` with `-Wuninitialized`; diagnostics are encoded inline with `expected-error` and `expected-note`.
- Important symbols: `foo()`, template `templ_test<T, C>()`, and `bar()` instantiating `templ_test<int, 2>(16)`. The variable set `i`, `j`, `k`, `z` is used to trigger clause validation and nesting rules.
- Covered diagnostics: non-loop statement after `teams loop`; illegal close nesting of `barrier`, `masked`, and `ordered`; duplicate `bind` and duplicate `collapse`; invalid `bind(other)` value; `collapse(2)` with only one following loop; invalid `order(foo)` value; undeclared identifiers in `private` and `reduction`; and invalid `lastprivate` items that are not associated loop iteration variables.
- Template angle: `templ_test` confirms that `collapse(C)` diagnostics survive template substitution and that instantiation notes point back from `bar()` to the template body.
- Dependencies: Clang’s OpenMP parser/sema and the `-verify` test harness. The comments explicitly anchor some expectations to OpenMP 5.1 nesting rules.
- Integration role: this is a front-end contract test for `teams loop` clause parsing and semantic enforcement, complementary to the codegen tests in neighboring files.
- Risks / watchpoints: wording-sensitive diagnostics are easy to break during parser/sema refactors. The test also assumes current OpenMP terminology and current “perhaps you forget...” helper text for ordered-region errors.
- Study notes: the file is organized by clause family and nesting rule, so it doubles as a compact checklist of `teams loop` restrictions currently enforced by Clang.
