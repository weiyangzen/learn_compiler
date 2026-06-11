# Research: sources/llvm-project/clang/test/OpenMP/taskloop_collapse_messages.cpp

Source group: `group-005981-7da41f098dae`
Grouped report: `Docs/researches/groups/group-005981-7da41f098dae_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_collapse_messages.cpp`
- Purpose: Diagnostics test for the `collapse` clause on `taskloop`.
- Important symbols/configuration: template `tmain<T,S,N,ST>` and `main()` feed non-constant expressions, non-positive integers, duplicate `collapse` clauses, invalid identifiers/types, malformed parentheses, and mismatched loop nest depth; notes on “as specified in 'collapse' clause” pin error attribution.
- Dependencies: OpenMP clause parser, constant-expression evaluation, loop-associated-statement analysis, template instantiation diagnostics.
- Integration role: Ensures `taskloop collapse` obeys both syntax rules and loop-structure requirements, including exact loop-count enforcement.
- Risks: Recovery after malformed clauses can shift subsequent loop-count diagnostics; constant-expression rules differ slightly between pre-C++11 and later modes, which this file intentionally exercises.
- Study notes: The strongest semantic checks here are not parser-only: they verify that the claimed collapse depth matches the number of immediately associated `for` loops.
