# Research: sources/llvm-project/clang/test/CIR/CodeGen/complex-compound-assignment.cpp

Source group: `group-005055-acdb83715a52`
Grouped report: `Docs/researches/groups/group-005055-acdb83715a52_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/complex-compound-assignment.cpp`
Purpose: validates compound assignment on complex values across add/sub/mul/div, mixed scalar-complex operands, `_Float16` promotion behavior, volatile C++ cases, and the C-only rule where `float += complex` stores only the real component. Important symbols are `foo` through `foo13`, dual-language RUN lines, check-prefix families (`CIR`, `CXX_CIR`, `C_CIR`, etc.), helper libcalls `__mulsc3`/`__divsc3`, and NaN fallback logic for floating complex multiply. Dependencies/integration: compares CIR high-level complex ops with CIR-lowered LLVM and OGCG, while also testing language-mode differences and volatile load/store preservation. Risks/study notes: this is one of the densest semantic files in the set; especially sensitive areas are `_Float16` promotion/truncation, volatile rereads, and C vs C++ result-type behavior in mixed scalar/complex compound assignments.
