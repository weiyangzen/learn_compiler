# Research: sources/llvm-project/clang/test/OpenMP/scope_messages.cpp

Source group: `group-005911-18b8de954fac`
Grouped report: `Docs/researches/groups/group-005911-18b8de954fac_research.md`

## `sources/llvm-project/clang/test/OpenMP/scope_messages.cpp`
Purpose: parser/semantic diagnostic test for invalid `omp scope` clause combinations under OpenMP 5.1.

Important symbols/configuration:
- `test1()` uses `var1`, `var2`, `var3`.
- The single directive intentionally combines `private(var1)`, `firstprivate(var3)`, and duplicated `nowait nowait`.
- `-verify=expected,omp51` ties diagnostics to the OpenMP 5.1 feature set.

Dependencies/integration role:
- Exercises Clang’s OpenMP directive parser and clause validation, not runtime lowering.
- Confirms version-gated behavior: `firstprivate` is rejected on `scope` here, and duplicate `nowait` is diagnosed.

Risks:
- Narrow coverage: only one malformed directive shape.
- Diagnostic wording is asserted exactly, so message churn will fail the test.

Study notes:
- This file is useful for determining allowed clause sets on `scope` in 5.1 versus later codegen coverage in `scope_codegen.cpp`.
