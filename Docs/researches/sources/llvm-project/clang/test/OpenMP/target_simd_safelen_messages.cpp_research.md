# Research: sources/llvm-project/clang/test/OpenMP/target_simd_safelen_messages.cpp

Source group: `group-005942-9f88d4a4b4fb`
Grouped report: `Docs/researches/groups/group-005942-9f88d4a4b4fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_safelen_messages.cpp`
Purpose: parser/sema test for `target simd safelen(...)` clause diagnostics. It checks syntax recovery, constant-expression enforcement, positivity rules, duplicate clause rejection, and template instantiation behavior.

Important symbols/configuration:
- `// RUN:` covers OpenMP and OpenMP-SIMD across C++98/C++11.
- `// expected-note@* 0+{{declared here}}` supports flexible constant-expression note matching.
- Template `tmain<T,S,N,ST>` drives cases where `ST`/`N` are compile-time integers and `argc`/`argv` are not.
- Positive examples: `safelen((ST > 0) ? 1 + ST : 2)` and `safelen(4)`.
- Negative examples: missing parentheses, empty clause, non-ICE expressions, nonpositive values, duplicated `safelen`, type names (`S`/`S1`), and assignment expressions in the clause.

Dependencies/integration role:
- Exercises OpenMP clause parsing and constant-expression checking in Clang sema.
- The final malformed pragma followed by `foo();` also checks directive-to-statement validation (`must be a for loop`).

Risks:
- Constant-expression diagnostics differ between C++98 and later; the test already branches on that.
- Error recovery around malformed pragmas is brittle and can change multiple subsequent diagnostics.

Study notes:
- `safelen` must be a strictly positive integral constant expression.
- Template non-type parameters are used to distinguish “compile-time known but invalid” (`N`, `ST <= 0`) from “not an ICE” (`argc`, `foobool(argc)`).
