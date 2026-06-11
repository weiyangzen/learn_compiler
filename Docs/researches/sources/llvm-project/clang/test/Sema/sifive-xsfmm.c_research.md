# Research: sources/llvm-project/clang/test/Sema/sifive-xsfmm.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/sifive-xsfmm.c`
Argument-constraint validation for SiFive matrix/misc vector intrinsics from `<sifive_vector.h>`. It checks range and multiple-of-N requirements on immediate-like parameters for `__riscv_sf_mm_*` and `__riscv_sf_vtzero_*`. This is semantic checking for intrinsic immediates, which is ABI/codegen relevant.
