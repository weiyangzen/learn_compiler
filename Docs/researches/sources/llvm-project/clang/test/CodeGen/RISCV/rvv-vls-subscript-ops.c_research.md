# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-vls-subscript-ops.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-vls-subscript-ops.c`
This file validates element access on fixed-length RVV vectors via `a[b]`, using the same fixed-VLEN typedef layer plus `size_t` indexing from `<stddef.h>`. Integration is simple but important: after extracting the fixed-width vector, Clang should emit `extractelement` for each scalar return type; the main study note is that subscripting is treated like ordinary vector element extraction, and the obvious risk is zero coverage for bounds behavior since indexes are unchecked.
