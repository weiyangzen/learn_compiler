# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_collapse_messages.cpp

Source group: `group-005935-7046df0a23c3`
Grouped report: `Docs/researches/groups/group-005935-7046df0a23c3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_collapse_messages.cpp`
Purpose: negative parser/semantic test for the `collapse` clause on `target parallel for simd`.

Important symbols/configuration:
- Uses template `tmain<T,S,N,ST>` and `main` to trigger diagnostics in both dependent and non-dependent contexts.
- Covers syntax failures, missing parens, non-constant expressions, non-positive values, duplicate `collapse`, type-name misuse, and loop-count mismatches.
- `RUN:` matrix checks `-fopenmp` and `-fopenmp-simd` under default/C++98/C++11.

Dependencies/integration role:
- Exercises Sema validation for OpenMP clause parsing and associated-loop counting.
- Template instantiations verify diagnostic quality across dependent expressions.

Risks:
- Diagnostic text is exact-match sensitive; wording changes in Sema will break the test.
- Mixed parser + semantic coverage in one file can make failures noisier to localize.

Study notes:
- Good reference for the expected distinction between syntax errors and “expected N loops” semantic errors.
