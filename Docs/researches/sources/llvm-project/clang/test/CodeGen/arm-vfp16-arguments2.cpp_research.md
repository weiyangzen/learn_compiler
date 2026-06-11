# Research: sources/llvm-project/clang/test/CodeGen/arm-vfp16-arguments2.cpp

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-vfp16-arguments2.cpp`
Purpose: C++ ABI follow-up for structs and inheritance patterns containing FP16 vectors. `S1`–`S5` probe whether derived/base layouts that include `float16x4_t` are treated as FP register aggregates or ordinary structs under soft, hard, and full-FP16 modes.

Dependencies/integration: C++ frontend only; no headers needed because all types are locally defined. Study note: `S5` is the control case with no FP16 vectors, showing that the special ABI handling is content-sensitive rather than inheritance-sensitive.
