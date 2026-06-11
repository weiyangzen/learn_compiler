# Research: sources/llvm-project/clang/test/Sema/rvv-required-features-invalid.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/rvv-required-features-invalid.c`
Negative required-feature checks for standard and SiFive RVV intrinsics. It covers 64-bit-only indexed load/store, missing SiFive extension intrinsics, missing `zvfbfmin` for bfloat16 types, and missing extension requirements like `zvfbfwma`/`xsfvfwmaccqqq`. Integration role is feature-gated intrinsic availability.
