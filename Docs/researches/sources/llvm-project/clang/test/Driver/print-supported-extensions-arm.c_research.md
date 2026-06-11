# Research: sources/llvm-project/clang/test/Driver/print-supported-extensions-arm.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-supported-extensions-arm.c`
Purpose: verifies the ARM `--print-supported-extensions` listing. Important content is the simpler two-column format and the extension names/descriptions for CRC, crypto, MVE, FP16, BF16, PACBTI, and CDE coprocessor variants. Integration role: user-facing capability discovery for ARM `-march` extensions. Risk/study note: unlike AArch64, this test does not bind to `FEAT_*` labels, so the contract is more presentation-oriented.
