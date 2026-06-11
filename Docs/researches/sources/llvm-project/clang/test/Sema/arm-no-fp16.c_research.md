# Research: sources/llvm-project/clang/test/Sema/arm-no-fp16.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-no-fp16.c`
Header-surface regression for Neon FP16 intrinsics when `-fp16` is disabled. It calls many `*_f16` load/store/convert/round/minmax intrinsics and expects implicit-declaration warnings plus incompatible-return-type errors, ensuring those names are not exposed without feature support. Study note: this file protects header gating rather than semantic feature diagnostics.
