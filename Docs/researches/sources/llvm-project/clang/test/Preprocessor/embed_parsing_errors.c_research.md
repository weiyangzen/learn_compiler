# Research: sources/llvm-project/clang/test/Preprocessor/embed_parsing_errors.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/embed_parsing_errors.c`
Purpose: analogous to the `__has_embed` error file but for actual `#embed` directives. Important symbols/configuration: malformed filenames, unknown params, broken `limit/offset/prefix/suffix/if_empty` syntax, mismatched delimiters. Dependencies: directive parser and balanced-token scanning for token-sequence params. Integration role: ensures non-crashing, precise diagnostics for bad embed directives. Risks: recovery is complex because `#embed` appears inside an initializer here. Study notes: token-sequence params intentionally accept non-evaluated expressions if delimiters balance.
