# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x2.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x2.c`
Purpose: Armv9-era performance-core test for `-mcpu=cortex-x2`. Important features include `AMUv1`, BF16, BTI, ETE, FPAC, `I8MM`, `MPAM`, `MTE/MTE2`, `NV/NV2`, `SVE/SVE2/SVE_BitPerm`, and speculation controls, with no visible `SPE`. Integration role: marks the X-line transition to the richer v9 feature family. Risk/study: useful baseline before `x3` and `x4`.
