# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_if_messages.cpp

Source group: `group-005938-5652cec438d4`
Grouped report: `Docs/researches/groups/group-005938-5652cec438d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_if_messages.cpp`
- Purpose: parser/sema diagnostics test for `if` clauses on `target parallel`.
- Important symbols/configuration: `foo`, `foobool`, template `tmain`, and `main` provide typed and templated contexts for invalid and valid clause forms; `-verify` comments encode expected diagnostics.
- The file exercises missing parentheses, empty expressions, extra tokens, invalid value references (`S`, `S1`), malformed expressions, duplicate `if` clauses, and OpenMP 4.5 directive-name modifiers `target:` and `parallel:`.
- Dependencies/integration: this is tied to Clang’s pragma parser and OpenMP semantic checks, not runtime lowering. It runs under both `-fopenmp` and `-fopenmp-simd`, and with/without explicit `-fopenmp-version=45`.
- Integration role: guards the grammar and clause-combination rules for `#pragma omp target parallel`, especially the rule that at most one unqualified `if` is allowed and that modifier-specific clauses cannot be duplicated.
- Risks: diagnostic text is part of the contract here; any wording change or parser recovery change can break the test. The template instantiation path is also important because parser/sema bugs often hide until dependent contexts are instantiated.
- Study notes: the key semantic distinction is between plain `if(...)` and modifier-qualified `if(target: ...)` / `if(parallel: ...)`; this file documents the allowed combinations more clearly than prose docs would.
