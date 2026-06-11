# Research: sources/llvm-project/clang/test/OpenMP/allocate_codegen_attr.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/allocate_codegen_attr.cpp`
Purpose: same lowering coverage as `allocate_codegen.cpp`, but via C++11 attribute spelling `[[omp::directive(...)]]` instead of pragmas. Important symbols mirror the pragma version (`St1::b`, globals, `foo<T>()`, `main`, `bar`). Dependencies are the OpenMP directive attribute parser plus normal OpenMP codegen/runtime ABI. Risk/study note: this file primarily guards parity between attribute and pragma spellings.
