# Research: sources/llvm-project/clang/test/CodeGen/arm-apcs-zerolength-bitfield.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-apcs-zerolength-bitfield.c`
Purpose: counterpart to the AAPCS test, but encoding APCS-GNU’s rule that zero-length bitfields force 4-byte alignment regardless of base type. Important symbols/config: same `t1`-`t21` style offset/size assertions; integration is target ABI layout divergence between APCS-GNU and AAPCS. Risks/study notes: especially useful because many patterns differ from the AAPCS file by only a few offsets, making accidental rule sharing visible.
