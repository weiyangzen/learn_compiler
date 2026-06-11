# Research: sources/llvm-project/clang/test/OpenMP/predefined_macro.c

Source group: `group-005907-21ae65c23a4b`
Grouped report: `Docs/researches/groups/group-005907-21ae65c23a4b_research.md`

## `sources/llvm-project/clang/test/OpenMP/predefined_macro.c`
- Purpose: verifies `_OPENMP` predefined macro behavior with and without `-fopenmp`, including `-fopenmp-simd`.
- Important symbols/config: `FOPENMP` controls which branch is compiled; expected `_OPENMP` value is `202011`; `expected-no-diagnostics` means the preprocessor contract itself is the test.
- Integration/risk/study: this is a frontend configuration test, not Sema. Any spec-version bump or policy change to define `_OPENMP` under `-fopenmp-simd` would require updating these expectations.
