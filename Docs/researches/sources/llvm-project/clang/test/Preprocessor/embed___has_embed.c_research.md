# Research: sources/llvm-project/clang/test/Preprocessor/embed___has_embed.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/embed___has_embed.c`
Purpose: comprehensive functional test for `__has_embed` statuses and parameter effects. Important symbols/configuration: `__STDC_EMBED_FOUND/NOT_FOUND/EMPTY`, parameters `limit`, `prefix`, `suffix`, `if_empty`, `clang::offset`, unsupported custom namespaces, and relative-path consistency with actual `#embed`. Dependencies: C23 `#embed` feature-test implementation plus embed search paths. Integration role: core user-visible contract for probing embeddable resources. Risks: very sensitive to path resolution and empty-file semantics; comments note a prior search-resolution mismatch bug. Study notes: the relative `./embed___has_embed.c` block is the practical integration check.
