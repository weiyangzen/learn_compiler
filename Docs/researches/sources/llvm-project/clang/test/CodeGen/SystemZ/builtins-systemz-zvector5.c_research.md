# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector5.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector5.c`
- Purpose: z17 positive codegen suite for newest vector facilities: element-mask generation, blends, 128-bit compares/arithmetic, ternary evaluate, and widened multiply-add families.
- Important symbols: `test_core`, `test_compare`, `test_integer`; globals include full 128-bit signed/unsigned/bool vector space.
- Configuration: `-target-cpu z17`, optimized IR plus asm checks.
- Dependencies: `<vecintrin.h>` and many SystemZ intrinsics such as `vgem*`, `veval`, `vavgq`, `vmahq`, `vmeg`, `vmog`, plus generic `icmp`, `ctlz`, `cttz`.
- Integration role: regression net for both front-end builtin exposure and backend support for z17’s 128-bit vector instruction set.
- Risks: 128-bit vector IR is represented partly as `i128` and partly as `<1 x i128>`-like comparisons; representation changes could invalidate exact checks.
- Study notes: especially useful for mapping signed vs unsigned 128-bit instruction pairs (`vchq` vs `vchlq`, `vmxq` vs `vmxlq`).
