# Research: sources/llvm-project/clang/test/Preprocessor/embed_dependencies.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/embed_dependencies.c`
Purpose: checks dependency-file emission includes resources referenced by both `__has_embed` and `#embed`. Important symbols/configuration: `-dependency-file -`, `-MT %s.o`, `<jk.txt>` in probe and `"Inputs/single_byte.txt"` in actual embed. Dependencies: dependency collector plus embed path resolution. Integration role: necessary for correct rebuilds when embedded assets change. Risks: easy to forget feature-test-only resources in dependency tracking. Study notes: comment explains the odd structure.
