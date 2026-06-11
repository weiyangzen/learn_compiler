# Research: sources/llvm-project/clang/test/Sema/arm64-neon-header.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm64-neon-header.c`
Header type-safety regression for AArch64 NEON. `foo` returns `vqmovun_high_s16`, expecting an incompatible-vector-types warning because the intrinsic returns `uint8x16_t` while the function claims `int16x8_t`. This guards signature exposure and vector-conversion diagnostics.
