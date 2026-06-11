# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_if_messages.cpp

Source group: `group-005951-c58928dc9595`
Grouped report: `Docs/researches/groups/group-005951-c58928dc9595_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_if_messages.cpp`
- Purpose: diagnostic coverage for `if` clause parsing and semantic rules on `target teams distribute parallel for`, including OpenMP 4.5 directive-name modifiers.
- Configuration: `-verify`, `-Wuninitialized`, `-ferror-limit 100`, both `-fopenmp` and `-fopenmp-simd`, with and without explicit `-fopenmp-version=45`.
- Important symbols: `foo`, `foobool`, forward-declared `S1`, template `tmain(T argc, S **argv)`, and `main`; both template and non-template copies of the same pragma matrix ensure diagnostics survive instantiation and ordinary parsing.
- Dependency surface: depends on Clang pragma parser, expression parsing, OpenMP clause multiplicity rules, and name-modifier validation for `parallel` and `target`.
- Integration role: checks malformed syntax (`if`, `if(`, missing `)`), extra tokens, invalid expressions, use of types as values, duplicate `if` clauses, allowed vs disallowed directive-name modifiers, and modifier-pairing rules requiring both `target` and `parallel` when multiple modified `if` clauses appear.
- Risks/edge cases covered: undeclared identifier `parallel` when colon syntax is malformed, invalid modifier `for`/`distribute`, duplicate modified clauses, and interaction with `default(none)` where `argc`/`argv` referenced inside `if` must receive explicit data-sharing attributes.
- Study notes: the file distinguishes plain `if(expr)` from modifier form `if(parallel: expr)` / `if(target: expr)`. Once one modified `if` is present, a second plain `if` is diagnosed as missing the complementary modifier rather than merely “duplicate”.
