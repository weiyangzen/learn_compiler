# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_xu_f_qf_rm.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_xu_f_qf_rm.c`
Purpose: unsigned policy-aware narrowing-clip tests with explicit RM.

Important symbols/configuration:
- `_rm_*` wrappers route RM literal `2`.
- Checks `.mask` variants with policy immediates `2`, `0`, `1`.

Dependencies/integration role:
- Completes the signed/unsigned x policy/RM matrix for `vfnrclip`.

Risks:
- Very generator-heavy; subtle renaming errors could survive casual review.

Study notes:
- Use this with the three previous `vfnrclip*` policy files as a full reference for API suffix semantics.
