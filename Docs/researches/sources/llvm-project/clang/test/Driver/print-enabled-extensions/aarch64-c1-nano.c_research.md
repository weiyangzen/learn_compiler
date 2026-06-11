# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-nano.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-nano.c`
Purpose: CPU-name mapping test for `-mcpu=c1-nano`. Important expected features include CHK/CLRBHB, FPAC/FHM, `LRCPC3`, `MTE/MTE2`, `SME/SME2`, `SPECRES2`, and `SVE_BitPerm`, but no `SPE` line in this visible output; dependencies are standard AArch64 target registration and `FileCheck`. Integration role: validates this vendor CPU model expands to a modern feature-rich set. Risk/study: vendor CPU tables are easy to accidentally diverge from sibling models.
