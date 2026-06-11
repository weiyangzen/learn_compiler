# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfmsub-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfmsub-out-of-range.c`
Purpose: verifies RM range checking for fused multiply-subtract intrinsics. It is the `vfmsub` sibling of the other fused FP negative tests.

Important symbols/configuration: `__riscv_vfmsub_*_f32m1_rm*` is called with invalid RM `5`; all checks expect `[0, 4]`. The matrix includes `_m`, `_tu`, `_tum`, `_tumu`, and `_mu`.

Dependencies/integration role: guards one more mnemonic family in the generated RVV FP builtin set. This helps prevent incomplete propagation of semantic attributes during header/builtin generation.

Risks/study notes: the primary study value is observing the uniform API suffix expansion across all fused floating families.
