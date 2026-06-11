# Research: sources/llvm-project/clang/test/Sema/vla-ext.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/vla-ext.c`
- Purpose: verifies how Clang diagnoses VLAs as extensions across C89/C99 and under `-Wvla`, `-Wvla-extension`, and related groups.
- Important symbols: one function-local `int array[n];` with multiple prefixed expected diagnostics (`expected-warning`, `wvla-warning`).
- Dependencies/integration: many RUN lines vary standard and warning group; this file is effectively a matrix test for diagnostic-group routing.
- Risks/study notes: the study value is the warning taxonomy, especially the distinction between “C99 feature” vs generic “variable length array used”.
