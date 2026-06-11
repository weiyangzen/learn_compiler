# Research: sources/llvm-project/clang/test/CodeGen/union-align.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/union-align.c`
Purpose: regression test that loading a vector member from a union preserves vector alignment. `u_t` contains scalar arrays and `__m128`; the risk is union access falling back to the smallest-member alignment and generating misaligned vector loads.
