# Research: sources/llvm-project/clang/test/OpenMP/simd_simdlen_messages.cpp

Source group: `group-005914-bcae4cbcef39`
Grouped report: `Docs/researches/groups/group-005914-bcae4cbcef39_research.md`

## `sources/llvm-project/clang/test/OpenMP/simd_simdlen_messages.cpp`
- Purpose: clause-diagnostic coverage for `simdlen(...)`, mirroring the `safelen` test but targeting the vector-length clause specifically.
- Important symbols: the same template pattern `tmain<T, S, N, ST>` is reused to exercise dependent constant expressions, invalid values, and recovery paths; `S1` and `foobool` again provide type/value and ICE failures.
- Dependencies/configuration: identical run matrix to the `safelen` file, covering `-fopenmp`, `-fopenmp-simd`, and C++98/C++11; expected notes are set up globally for declaration-site references.
- Integration role: checks the full `simdlen` validation surface: missing parentheses, empty clause, unmatched `)`, extra trailing tokens, non-ICE expressions, multiple `simdlen` clauses on one directive, non-value type names, non-integral expressions, and template-instantiation diagnostics.
- Risks: because the file intentionally mirrors `safelen`, parser or diagnostic refactors can create accidental divergence between the two clause implementations; constant-evaluation wording is again sensitive to language mode.
- Study notes: best read side-by-side with `simd_safelen_messages.cpp` to see whether Clang keeps `simdlen` and `safelen` validation behavior aligned except for clause naming.
