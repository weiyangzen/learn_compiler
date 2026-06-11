# Research: sources/llvm-project/clang/test/Headers/hexagon-hvx-ieee-headers.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/hexagon-hvx-ieee-headers.c`
- Purpose: Feature-gating test for HVX IEEE floating-point intrinsics.
- Notes: `Q6_Vhf_vabs_Vhf` should exist only when `+hvx-ieee-fp` is enabled and lower to `llvm.hexagon.V6.vabs.hf.128B`; otherwise it must be undeclared.
