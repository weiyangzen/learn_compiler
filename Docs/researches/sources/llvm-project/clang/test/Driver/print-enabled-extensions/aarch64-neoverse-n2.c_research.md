# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-n2.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-n2.c`
Purpose: modern server-core test for `-mcpu=neoverse-n2`. Important features include `AMUv1`, BF16, BTI, ETE, FPAC, `I8MM`, `MPAM`, `MTE/MTE2`, `NV/NV2`, `SVE/SVE2/SVE_BitPerm`, and speculation controls, but not visible `AMUv1p1`, `ECV`, `FGT`, `HCX`, or `SPE`. Integration role: anchors a modern Neoverse baseline before the `n3` expansion. Risk/study: essentially the server analogue of the `x2`/`a710` profile.
