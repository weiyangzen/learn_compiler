# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_safelen_messages.cpp

Source group: `group-005962-3c631a79af9a`
Grouped report: `Docs/researches/groups/group-005962-3c631a79af9a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_safelen_messages.cpp`
- Purpose: Diagnostic test for `safelen(...)` parsing and constant-expression validation on `target teams distribute parallel for simd`.
- Important symbols/config: Template parameters `N` and `ST` let the file probe compile-time positive/negative constants during instantiation; `foobool` and `argv` cases test non-ICE expressions and wrong types. Both full OpenMP and `-fopenmp-simd` run the same expectations.
- Dependencies: OpenMP clause parser, integer constant expression evaluation, positivity checks, duplicate-clause detection, and template-instantiation note emission.
- Integration role: Verifies malformed syntax, empty/missing parens, extra-token warnings, repeated `safelen` rejection, “strictly positive integer value” enforcement, type errors for non-integral expressions, and error recovery when the following statement is not a `for` loop.
- Risks: Diagnostics depend on C++ language mode (`C++98` vs newer ICE wording) and on template-instantiation note stability. The nested `safelen(safelen(tmain<...>` case is intentionally malformed and can be fragile under parser recovery changes.
- Study notes: `safelen((ST > 0) ? 1 + ST : 2)` is a valid template-dependent ICE case; `safelen(N)` becomes invalid in the instantiated negative-`N` test; the final malformed pragma also validates that parser recovery still diagnoses “statement after pragma must be a for loop.”
