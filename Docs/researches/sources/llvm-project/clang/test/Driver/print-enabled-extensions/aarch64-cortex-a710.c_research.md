# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a710.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a710.c`
Purpose: modern big-core test for `-mcpu=cortex-a710`. Important expected features include `AMUv1`, BF16, BTI, ETE, FPAC, `I8MM`, `MPAM`, `MTE/MTE2`, `NV/NV2`, `SVE/SVE2/SVE_BitPerm`, and speculation controls, but not visible `SPE` or `ECV/FGT/HCX`. Integration role: establishes a modern Armv9 big-core baseline. Risk/study: sits between older `a78`-class CPUs and later `a720`-class profiles.
