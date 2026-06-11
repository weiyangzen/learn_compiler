# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v2.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v2.c`
Purpose: verifies the printed enabled-extension list for `-mcpu=neoverse-v2`. The notable symbols are newer features relative to v1 such as `FEAT_BTI`, `FEAT_MTE/MTE2`, `FEAT_SB`, `FEAT_SPECRES`, `FEAT_SVE2`, `FEAT_TRBE`, and `FEAT_CSV2_2`; dependencies remain lit `%clang` plus `FileCheck`. Integration role: ensures the driver exposes the more advanced Neoverse v2 contract. Risk/study note: this file is sensitive to exact feature evolution and output ordering.
