# Research: sources/llvm-project/clang/test/Lexer/has_feature_c1x.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_c1x.c`
Purpose: checks C11/C1x feature macros under `__has_feature` and `__STDC_VERSION__`. Important symbols/config: probes atomics, static assertions, generic selections, alignas/alignof, thread_local, and emits `is_c1x()` vs `is_not_c1x()`. Dependencies/integration: language-standard selection exposed through the preprocessor. Risks/study notes: good baseline for C89/C99/C11 mode transitions.
