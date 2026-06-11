# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-olympus.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-olympus.c`
Purpose: verifies `-mcpu=olympus` produces a very broad Armv9-era feature table. Key symbols include `FEAT_CHK`, `FAMINMAX`, `FP8*`, `LUT`, `MEC`, `SVE_AES`, `SVE_SHA3`, and `SVE_SM4`, in addition to standard crypto/SVE2/MTE/RME items. Integration role: tests an aggressive vendor CPU preset with both scalar and vector crypto/FP extensions. Risk/study note: because it mixes many late-generation features, it is brittle to extension renames and description edits.
