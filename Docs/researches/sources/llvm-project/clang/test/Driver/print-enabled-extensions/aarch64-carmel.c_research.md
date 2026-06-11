# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-carmel.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-carmel.c`
Purpose: tests an older/custom CPU model via `-mcpu=carmel`. Important checked features are a much smaller set: AES/PMULL, CRC32, DPB, FP16, LOR/LSE, PAN/PAN2, RAS/RDM, SHA1/SHA256, UAO, and VHE. Integration role: keeps older vendor cores from silently inheriting newer features. Risk/study: the negative `FEAT_` check matters here because omissions are as important as inclusions.
