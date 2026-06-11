# Research: sources/llvm-project/clang/test/Sema/arm-neon-types.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-neon-types.c`
Type-checking regression for NEON intrinsics. It ensures compatible vector conversions are silent, incompatible ones warn or error, immediate ranges are enforced, vector typedef interoperability works, and pointer types to load/store intrinsics are checked. The self-include pattern also guards header inline behavior in mixed C/external-inline scenarios.
