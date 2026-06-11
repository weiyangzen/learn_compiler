# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_num_threads_messages.cpp

Source group: `group-005939-81f33f3f5d36`
Grouped report: `Docs/researches/groups/group-005939-81f33f3f5d36_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_num_threads_messages.cpp`
Purpose: parser/sema diagnostics test for invalid and valid `num_threads` clauses on `#pragma omp target parallel`, including OpenMP 6.0 `strict:` modifier handling.

Important symbols/configuration:
- `RUN:` lines use Clang’s `-verify` harness under `-fopenmp` and `-fopenmp-simd`; OpenMP 6.0 coverage is gated by `-DOMP60 -fopenmp-version=60` and separate `omp60-*` expectations.
- Helpers are minimal: `foo()`, `foobool(int)`, forward-declared `struct S1`, macro `redef_num_threads(a,b)`, and template `tmain<T,S,N>`.
- The template is deliberate: it forces instantiation-time diagnostics for dependent expressions like `N` and nested `tmain<int, char, -1>(...)`.

Dependencies/integration role:
- Covers syntax errors: missing `(`, empty clause, missing expression, missing `)`, extra trailing tokens.
- Covers semantic checks: non-integral expressions (`char *`), non-values (`S`, `S1`), duplicate `num_threads` clauses, and non-positive constants.
- OpenMP 6.0-only coverage validates `num_threads(strict: expr)` parsing, rejects unknown modifiers, missing `:`, malformed modifier forms, and mixed strict/non-strict duplicates.
- Macro expansion case `redef_num_threads` ensures clause parsing survives macro substitution.

Risks:
- Diagnostic tests are wording-sensitive; even small frontend message changes will break expectations.
- Some cases intentionally rely on cascaded parse errors, so edits to recovery behavior may require broad expectation updates.
- `-Wuninitialized` is enabled, but the file’s core value is OpenMP diagnostics, not general warning behavior.

Study notes:
- This file is a compact map of accepted vs rejected `num_threads` grammar for `target parallel`.
- The `OMP60` block is the key delta from older behavior: `strict:` is the only accepted modifier, and it still requires a strictly positive integral expression.
- Template-instantiation notes are part of the contract here, not incidental output.
