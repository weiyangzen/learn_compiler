# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_safelen_messages.cpp

Source group: `group-005936-897e184d3fe7`
Grouped report: `Docs/researches/groups/group-005936-897e184d3fe7_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_safelen_messages.cpp`
- Purpose: negative coverage for the `safelen` clause on `target parallel for simd`.
- Important symbols/config: template `tmain<T,S,N,ST>` and `main` exercise dependent and non-dependent clause arguments; `foobool`, `S1`, and template parameters provide malformed/non-constant/non-value cases.
- Dependencies: OpenMP parser, constant-expression evaluation, positive-integer validation, duplicate-clause rejection, C++ mode differences for invalid ICE diagnostics, and loop-form validation after the pragma.
- Integration role: ensures Clang rejects missing parentheses, empty arguments, non-ICE values, zero/negative values, duplicate `safelen` clauses, type names used as values, and malformed pragmas that are not followed by a `for` loop.
- Risks/study notes: this test is sensitive to exact constant-expression wording and to template-instantiation note locations; the C++98 vs newer split around `char *` diagnostics is an intentional compatibility check.
