# Research: sources/llvm-project/clang/test/Preprocessor/embed_path_chevron.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/embed_path_chevron.c`
Purpose: positive path-resolution test for chevron `#embed` with `--embed-dir`. Important symbols/configuration: `<single_byte.txt>` should embed `'b'`. Dependencies: embed search path resolution. Integration role: validates include-style search semantics for angle-bracket form. Risks: fixture-dependent. Study notes: contrasted with quoted path next.
