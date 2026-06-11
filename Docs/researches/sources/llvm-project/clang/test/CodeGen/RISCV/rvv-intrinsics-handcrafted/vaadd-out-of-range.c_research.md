# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vaadd-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vaadd-out-of-range.c`
Purpose: negative tests for immediate-range checking on signed averaging-add intrinsics. It covers vector-vector, vector-scalar, masked, and all visible tail/mask policy suffixes.

Important symbols/configuration: every call passes immediate `5` to a family that expects `[0, 3]`, using `__riscv_vaadd_*_i32m1*` forms over `vint32m1_t`. The file is syntax-only with `-verify`.

Dependencies/integration role: frontend-only validation for intrinsic immediate constraints exposed through `<riscv_vector.h>`. The policy suffix matrix mirrors the large intrinsic API surface and ensures checks are consistently wired across overloads.

Risks/study notes: repetitive files like this mainly guard table-driven builtin metadata. If one variant is omitted from diagnostics wiring, this pattern catches it.
