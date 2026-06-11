# Research: sources/llvm-project/clang/test/Preprocessor/x86_amx_target_features.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/x86_amx_target_features.c`
Purpose: tests x86 AMX predefines. It ensures `-mamx-tile`, `-mamx-bf16`, and `-mamx-int8` define `__AMX_TILE__`, `__AMX_BF16__`, and `__AMX_INT8__` appropriately, and that disabling tile suppresses dependent BF16/INT8 macros. Integration role is dependency-aware target-feature exposure. Study note: this file makes the implication “BF16/INT8 require TILE” explicit.
