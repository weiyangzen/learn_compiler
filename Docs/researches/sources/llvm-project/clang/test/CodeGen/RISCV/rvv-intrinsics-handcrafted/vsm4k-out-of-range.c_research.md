# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vsm4k-out-of-range.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vsm4k-out-of-range.c`
- Purpose: Same style of negative immediate-range checking for `__riscv_vsm4k_vi_u32m1*`, rejecting `33` outside `[0, 31]`.
- Symbols/config: Requires `+zvksed +experimental`; tests plain and `_tu` forms under `-verify`.
- Integration/risk/study: This complements `vsm3c-out-of-range.c` for a different crypto extension family. Coverage is semantic-only and limited to one type and one invalid value.
