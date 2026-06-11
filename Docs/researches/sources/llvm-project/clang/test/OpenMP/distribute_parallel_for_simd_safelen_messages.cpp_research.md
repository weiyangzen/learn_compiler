# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_safelen_messages.cpp

Source group: `group-005863-e8440cdcb045`
Grouped report: `Docs/researches/groups/group-005863-e8440cdcb045_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_safelen_messages.cpp`
- Purpose: parser/semantic diagnostics for the `safelen` clause on `distribute parallel for simd`, with some `parallel for simd` coverage in `main`.
- Important configuration: runs under `-fopenmp` and `-fopenmp-simd` for C++98/C++11; `// expected-note@* 0+{{declared here}}` supports dependent-expression note matching.
- Important symbols: `tmain<T,S,N,ST>` uses template parameters `N` and `ST` to generate positive, negative, and dependent values; `foobool`, forward-declared `S1`, and `main` mirror non-template cases.
- Coverage: missing parentheses, empty clause, non-ICE expressions, non-positive values, extra trailing tokens, duplicate `safelen` clauses, invalid type/name references, assignment expressions with standard-dependent ICE diagnostics, and malformed pragmas that no longer guard a `for` loop.
- Integration role: validates that clause checking is enforced on the combined directive stack and that ICE/positivity rules are diagnosed consistently in template and non-template code.
- Risks: dependent-value behavior and C++98 vs C++11 ICE wording are easy regression points; this file is sensitive to parser recovery because several tests intentionally leave pragmas unterminated.
- Study notes: useful for distinguishing “must be an integral constant expression” from “must be strictly positive”, and for seeing how parser recovery affects the follow-on “statement after pragma must be a for loop” diagnostic.
