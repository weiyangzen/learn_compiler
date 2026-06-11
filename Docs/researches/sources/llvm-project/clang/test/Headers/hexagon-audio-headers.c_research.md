# Research: sources/llvm-project/clang/test/Headers/hexagon-audio-headers.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/hexagon-audio-headers.c`
- Purpose: Tests Hexagon audio intrinsic availability differences between v67t and v68.
- Notes: `Q6_R_clip_RI` and `Q6_P_cround_PI` should lower to `llvm.hexagon.A7.*` on v67t but be undeclared on v68; this verifies CPU-feature gating in `hexagon_protos.h`.
