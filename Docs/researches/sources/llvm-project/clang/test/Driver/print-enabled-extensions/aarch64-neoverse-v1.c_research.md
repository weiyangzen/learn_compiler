# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v1.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v1.c`
Purpose: regression test for `--print-enabled-extensions` with `--target=aarch64 -mcpu=neoverse-v1`. Important checks are the exact FEAT table, especially crypto/SVE/LSE/NV/PAuth/RAS coverage, plus `--implicit-check-not=FEAT_` to reject stray feature rows; it depends on `aarch64-registered-target`, `%clang`, and `FileCheck`. Integration role: locks the CPU-name to feature-set mapping exposed by the driver. Risk/study note: failures can come from feature additions, reordered output, or wording changes in descriptions.
