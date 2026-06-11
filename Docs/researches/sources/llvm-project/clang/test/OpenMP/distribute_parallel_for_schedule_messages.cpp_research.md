# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_schedule_messages.cpp

Source group: `group-005857-5678e4698818`
Grouped report: `Docs/researches/groups/group-005857-5678e4698818_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_schedule_messages.cpp`
- Purpose: Negative semantic/parsing test for `schedule(...)` on `#pragma omp distribute parallel for`, duplicated in both a template and `main` to exercise dependent and non-dependent cases.
- Important symbols/configuration: `foobool(int)` supplies non-constant but integral expressions; forward-declared `struct S1`; template `tmain<T, S, N, ST>`; `RUN:` uses `-verify` under both `-fopenmp` and `-fopenmp-simd`, plus `-Wuninitialized`.
- Dependencies: Frontend parser and OpenMP semantic analysis only; no runtime/codegen behavior is checked.
- Integration role: Regression coverage for diagnostics around malformed clause syntax, invalid schedule kinds, duplicate `schedule` clauses, invalid chunk expressions, non-value references (`S`, `S1`), non-integral expressions (`argv[1]=2`), and bad trailing statements after the pragma.
- Risks: Diagnostic wording is tightly pinned by `expected-error`/`expected-note`, so even benign phrasing changes will fail the test. Template instantiations amplify failures and make line-coupled notes more fragile.
- Study notes: The file distinguishes parser failures from semantic failures. Examples include missing parentheses, `runtime` with an illegal chunk, negative or zero chunk values (`-5`, `N` when negative in instantiation), and multiple `schedule` clauses on one directive. The final malformed `schedule(dynamic, schedule(...` case also checks that bad directive syntax does not hide the “statement must be a for loop” diagnostic.
