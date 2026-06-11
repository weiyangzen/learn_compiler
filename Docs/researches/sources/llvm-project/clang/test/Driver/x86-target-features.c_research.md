# Research: sources/llvm-project/clang/test/Driver/x86-target-features.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/x86-target-features.c`
Broad older-style x86 target-feature coverage: x87, MMX/3DNow warnings, SSE family, AES, AVX families, BMI/FMA/XOP/SHA/XSAVE/etc. Its main value is confirming exact feature-bit spellings and a few deprecation warnings (`-mmpx`) at the driver-to-cc1 boundary.
