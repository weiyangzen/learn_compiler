# Research: sources/llvm-project/clang/test/Driver/systemz-float-01.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/systemz-float-01.c`
Purpose: validates SystemZ handling of `-mhard-float`/`-msoft-float` and explicit rejection of `-mfloat-abi=*`. Important outputs are `-msoft-float -mfloat-abi soft` for soft-float and diagnostics for unsupported `-mfloat-abi`; integration role is preserving target-specific option surface differences from other architectures. Risk: users often expect generic `-mfloat-abi`, so diagnostics matter.
