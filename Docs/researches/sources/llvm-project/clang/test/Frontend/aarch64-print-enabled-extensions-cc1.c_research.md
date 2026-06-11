# Research: sources/llvm-project/clang/test/Frontend/aarch64-print-enabled-extensions-cc1.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/aarch64-print-enabled-extensions-cc1.c`
Purpose: explores `-print-enabled-extensions` behavior under conflicting `-target-feature` toggles. Symbols/config: many RUN matrices, `FEAT_*` tables, `__ARM_FEATURE_SVE2`, inline asm requiring SVE2. Deps/integration: target feature resolution, driver vs cc1 differences, parser/MC mismatch. Risks/study: file explicitly documents current inconsistency between printed features, frontend semantics, and assembly acceptance.
