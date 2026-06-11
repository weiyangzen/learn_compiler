# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_safelen_messages.cpp

Source group: `group-005969-99da4dd253fb`
Grouped report: `Docs/researches/groups/group-005969-99da4dd253fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_safelen_messages.cpp`
- Purpose: diagnostic test for `safelen(...)` on `target teams distribute simd`.
- Important symbols/configuration: templated `tmain<T,S,N,ST>()` and non-template `main()` exercise missing parentheses, empty clauses, non-constant expressions, non-positive values, duplicate clauses, type/value confusion, malformed expressions, and bad trailing statements.
- Dependencies: depends on `-verify` expected diagnostics only; no runtime/offload codegen. Uses C++98 vs C++11 splits for constant-expression typing diagnostics around `argv[1]=2`.
- Integration role: validates parser and semantic enforcement that `safelen` requires a strictly positive integral constant expression and may appear only once.
- Risks: the template instantiation cases intentionally combine parse failures and template notes, which can become noisy if constant-expression diagnostics change. The file also checks statement-form enforcement after the pragma.
- Study notes: the test demonstrates three distinct validation layers: pragma syntax, constant-expression evaluation, and semantic range checking (`> 0`). The final malformed nested `safelen(safelen(...` case is mainly a parser recovery stress case.
