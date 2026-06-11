# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_x_f_qf.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_x_f_qf.c`
Purpose: policy-aware, non-overloaded signed narrowing-clip tests covering tail/mask policy suffixes.

Important symbols/configuration:
- Wrappers are explicit, e.g. `_tu`, `_tum`, `_tumu`, `_mu`.
- Unmasked `_tu` forms pass `maskedoff` through as the first intrinsic operand.
- Masked variants lower to `.mask` intrinsics with policy immediates:
  - `2` for `_tum`
  - `0` for `_tumu`
  - `1` for `_mu`
- Default RM remains `7`.

Dependencies/integration role:
- Validates policy suffix decoding in Clang’s builtin layer, not just type dispatch.

Risks:
- Policy bugs are easy to introduce because only the trailing immediate changes while signatures remain nearly identical.
- Non-overloaded APIs are verbose and generator-dependent.

Study notes:
- This file is the clearest place to learn the policy-immediate encoding for this intrinsic family.
