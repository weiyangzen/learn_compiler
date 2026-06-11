# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_x_f_qf_rm.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_x_f_qf_rm.c`
Purpose: same policy matrix as above, but with explicit rounding-mode arguments.

Important symbols/configuration:
- `_rm_*` wrappers pass RM literal `2`.
- Policy immediates remain `2`, `0`, `1` for `_tum`, `_tumu`, `_mu`.

Dependencies/integration role:
- Separates RM handling from policy handling and ensures both scalar control channels reach LLVM intact.

Risks:
- Highest scalar-operand density in this subset: maskedoff, `rs1`, `rm`, `vl`, and sometimes mask, so argument-order regressions are plausible.

Study notes:
- Compare against the previous file to understand which immediate encodes RM and which encodes policy.
