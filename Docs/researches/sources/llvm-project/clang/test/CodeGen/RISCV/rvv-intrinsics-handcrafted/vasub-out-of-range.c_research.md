# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vasub-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vasub-out-of-range.c`
Purpose: negative coverage for signed averaging-subtract intrinsics with invalid rounding/immediate operand. It parallels the `vaadd` file structure.

Important symbols/configuration: uses `__riscv_vasub_*_i32m1*` over `vint32m1_t`, always passing `5` where `[0, 3]` is required. All visible policy variants are included: plain, `_m`, `_tu`, `_tum`, `_tumu`, `_mu`.

Dependencies/integration role: protects the semantic tables behind a large family of generated headers. It confirms that every API entrypoint in the family routes through the same immediate constraint logic.

Risks/study notes: because the file is purely diagnostic, it will not catch backend lowering bugs. It is best read as a completeness check across suffix variants.
