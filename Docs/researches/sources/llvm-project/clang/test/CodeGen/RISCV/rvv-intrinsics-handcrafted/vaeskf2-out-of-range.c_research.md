# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vaeskf2-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vaeskf2-out-of-range.c`
Purpose: same style as `vaeskf1-out-of-range.c`, but for the `vaeskf2` AES key-schedule intrinsic. It verifies immediate range enforcement on another crypto operation signature.

Important symbols/configuration: tested functions are `__riscv_vaeskf2_vi_u32m1` and `_tu`, again with bad immediate `33` and expected range `[0, 31]`. The visible distinction is that `vaeskf2` takes both `vd` and `vs2`.

Dependencies/integration role: ensures consistency across multiple crypto builtin definitions under `+zvkned`. It guards frontend validation for a specialized extension path that could drift independently from core RVV intrinsics.

Risks/study notes: this file is minimal but helps isolate whether failures belong to a single builtin family or the shared crypto immediate-checking logic.
