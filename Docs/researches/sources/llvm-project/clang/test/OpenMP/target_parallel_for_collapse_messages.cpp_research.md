# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_collapse_messages.cpp

Source group: `group-005933-4f940ce8a434`
Grouped report: `Docs/researches/groups/group-005933-4f940ce8a434_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_collapse_messages.cpp`
- Purpose: parser/semantic diagnostics test for malformed or semantically invalid `collapse` clauses on `target parallel for`.
- Important symbols/config: template `tmain`, helper `foobool`, forward decl `S1`, and many `expected-error`/`expected-note` annotations covering missing parentheses, non-constant expressions, non-positive values, duplicate clauses, and loop-count mismatches.
- Dependencies: Clang verify mode across default/C++98/C++11 and both `-fopenmp` / `-fopenmp-simd`.
- Integration role: exercises Sema validation paths for clause parsing and canonical loop counting, including instantiated-template diagnostics.
- Risks/study notes: useful for understanding OpenMP clause diagnostics precedence; several cases intentionally stack parser and semantic errors on one pragma.
