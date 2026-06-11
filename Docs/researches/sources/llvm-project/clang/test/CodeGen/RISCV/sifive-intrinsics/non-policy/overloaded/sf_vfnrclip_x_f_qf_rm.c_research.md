# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_x_f_qf_rm.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_x_f_qf_rm.c`
Purpose: same intrinsic family as above, but explicitly tests overloaded APIs that take a rounding-mode argument.

Important symbols/configuration:
- Every wrapper passes literal `2` as the RM and FileCheck expects `i64 2`.
- Masked variants still use policy immediate `i64 3`.

Dependencies/integration role:
- Confirms explicit-RM overloads bypass the default `7` behavior and preserve the same vector/mask typing.

Risks:
- Easy place for argument-order bugs: `rs1`, `rm`, and `vl` are all scalar operands.
- If the header accidentally routes explicit-RM calls to default-RM builtins, only this file should fail.

Study notes:
- Compare directly with the non-`_rm` file: only the RM immediate changes.
