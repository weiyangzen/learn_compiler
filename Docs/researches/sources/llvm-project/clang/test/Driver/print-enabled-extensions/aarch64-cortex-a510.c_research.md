# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a510.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a510.c`
Purpose: CPU mapping test for `-mcpu=cortex-a510`. Notable features are `AMUv1`, BF16, BTI, ETE, FPAC, `I8MM`, `MPAM`, `MTE/MTE2`, `NV/NV2`, and `SVE/SVE2/SVE_BitPerm`, but no `AMUv1p1`, `ECV`, `FGT`, or `HCX`. Integration role: anchors an earlier Armv9 little-core feature profile. Risk/study: good comparison point for `cortex-a520`.
