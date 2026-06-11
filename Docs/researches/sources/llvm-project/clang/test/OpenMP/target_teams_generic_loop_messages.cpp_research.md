# Research: sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_messages.cpp

Source group: `group-005974-828f4df1e54a`
Grouped report: `Docs/researches/groups/group-005974-828f4df1e54a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_messages.cpp`
Purpose: semantic diagnostics test for invalid `target teams loop` usage. It checks parser/semantic enforcement of nesting rules, clause duplication, bad clause values, insufficient loop depth under `collapse`, illegal `lastprivate` operands, undeclared identifiers, and forbidden directive-name modifiers on `if`.

Important symbols/configuration: `foo()` contains the negative cases; `templ_test<T, C>()` covers template-dependent diagnostics for `collapse(C)` and `lastprivate(z)`; `bar()` triggers instantiation with `templ_test<int, 2>(16)`. `// expected-error` and `// expected-note` annotations are the test oracle.

Dependencies/integration role: depends on Clang’s OpenMP parser, semantic analysis, template instantiation diagnostics, and region-nesting validation. It is a front-end contract test rather than a codegen test.

Risks: wording-sensitive; even small diagnostic text changes will break the test. Some cases intentionally encode OpenMP spec language into the expected message, so maintenance cost is higher when diagnostics are refined. Template-instantiation notes are also easy to perturb.

Study notes: this file is a compact map of `target teams loop` semantic restrictions visible from the front end: only `teams|parallel|thread` are valid `bind` values, `order` accepts `concurrent`, `lastprivate` is limited to associated loop IVs, and `if(teams:...)` / `if(parallel:...)` are explicitly rejected for this directive.
