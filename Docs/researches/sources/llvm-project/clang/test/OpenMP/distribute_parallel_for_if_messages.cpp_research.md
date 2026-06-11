# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_if_messages.cpp

Source group: `group-005854-5afd018a7c6b`
Grouped report: `Docs/researches/groups/group-005854-5afd018a7c6b_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_if_messages.cpp`
- Purpose: semantic/parser diagnostic test for `if` clauses on `#pragma omp distribute parallel for`, covering malformed syntax, invalid expressions, duplicate clauses, and allowed/disallowed directive-name modifiers.
- Configuration surface: `RUN:` lines execute `-verify` under both `-fopenmp` and `-fopenmp-simd`, with and without explicit `-fopenmp-version=45`, plus `-Wuninitialized`. This ensures the same front-end diagnostics are stable across OpenMP modes.
- Important symbols: trivial helpers `foo()` and `foobool(int)`; `xxx(int)` for uninitialized-condition warning coverage; incomplete type `struct S1`; templated `tmain<T,S>` and non-template `main` duplicate most cases to ensure diagnostics work in both dependent and non-dependent contexts.
- Diagnostic cases exercised: missing parentheses after `if`, empty `if()`, missing closing `)`, extra trailing `)`, non-value references (`S`, `S1`), malformed token streams like `argc argc` / `1 0`, bad nested syntax `if(if(...`, assignment-in-clause parse failure `argv[1]=2`, duplicate `if` clauses, and uninitialized variable use in `if(cond)`.
- Modifier-specific coverage: `if(parallel : argc)` is accepted; `if(for:argc)` and `if(distribute : argc)` are rejected because those modifiers are not allowed on this directive. The test also checks the rule that once an `if(parallel: ...)` clause is present, another `if` is forbidden, with a dedicated diagnostic for duplicate `parallel` modifiers.
- Integration role: this file anchors OpenMP clause parsing/semantic rules for Clang’s front end before codegen. It complements the codegen test by proving which source forms should be accepted versus rejected for the same directive family.
- Risks and brittleness: `-verify` tests are coupled to exact diagnostic wording and note locations, so parser refactors or wording cleanup can require mass expectation edits. The template cases are especially useful because dependent-name handling can regress separately from ordinary parsing.
- Study notes: the accepted forms are intentionally sparse; most lines are negative tests. The key semantic takeaway is that for `distribute parallel for`, the only named `if` modifier shown as valid here is `parallel`, and only once.
