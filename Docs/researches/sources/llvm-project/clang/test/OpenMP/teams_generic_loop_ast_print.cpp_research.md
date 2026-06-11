# Research: sources/llvm-project/clang/test/OpenMP/teams_generic_loop_ast_print.cpp

Source group: `group-006013-65591250ce57`
Grouped report: `Docs/researches/groups/group-006013-65591250ce57_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_generic_loop_ast_print.cpp`

- Purpose: AST-print regression test for `#pragma omp teams loop` syntax, ensuring parsed directives print back in normalized source form, including through template instantiation and PCH.
- Configuration surface: `-fsyntax-only -verify` for no-diagnostic parse, `-ast-print | FileCheck` for textual round-trip, plus a PCH compile/reprint path.
- Important symbols:
  - `templ_foo<T, C>(T t)` checks templated `teams loop` printing with `collapse(C)`, `reduction`, `lastprivate`, `bind(thread)`, and `num_teams(C+2)`.
  - `templ_foo<int, 2>` is implicitly validated through the printed specialization form.
  - `test()` covers `target map(MTX)` plus several `teams loop` clause combinations: `collapse`, `private`, `lastprivate`, `order(concurrent)`, `bind(parallel)`, `bind(teams)`, `num_teams`, `thread_limit`, `default(none)`, `firstprivate`, `shared`, `allocate`, and `reduction`.
  - `nobindingfunc()` checks the minimal `teams loop` form.
  - `bar()` forces template instantiation of `templ_foo<int,2>`.
- Dependencies visible in source: OpenMP parser/AST printer, FileCheck, template instantiation, and PCH serialization/deserialization.
- Integration role: protects the front-end’s AST pretty-printer and directive representation, not runtime lowering. It verifies that parsed OpenMP clauses survive printing with canonical formatting.
- Key observed behaviors:
  - `map(MTX)` prints canonically as `map(tofrom: MTX)`.
  - Clause formatting is normalized (`reduction(+: z)` spacing, explicit `bind(...)`, preserved `collapse` and `num_teams` expressions).
  - Explicit specialization printing shows instantiated constants, e.g. `collapse(2)` and `num_teams(2 + 2)`.
- Risks: printer tests are whitespace- and canonicalization-sensitive; harmless formatting changes can fail them. Variables like `z`/`z1` are not initialized, but this file intentionally tests parse/print shape rather than semantic warnings.
- Study notes: this is the best file here for learning what Clang considers the canonical printed surface syntax of `teams loop`, especially when `target` and template instantiation are involved.
