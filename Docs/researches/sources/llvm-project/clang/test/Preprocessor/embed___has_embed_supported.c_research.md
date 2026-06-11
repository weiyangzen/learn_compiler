# Research: sources/llvm-project/clang/test/Preprocessor/embed___has_embed_supported.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/embed___has_embed_supported.c`
Purpose: narrower positive test for supported `__has_embed` parameter combinations. Important symbols/configuration: chained `suffix`, `limit`, `prefix`, `clang::offset`, and empty-result transitions to `__STDC_EMBED_EMPTY`. Dependencies: parameter-composition logic. Integration role: complements the big functional file with pure “supported combo” coverage. Risks: low. Study notes: useful quick reference for accepted parameter ordering.
