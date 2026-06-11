# Research: sources/llvm-project/clang/test/Preprocessor/embed___has_embed_parsing_errors.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/embed___has_embed_parsing_errors.c`
Purpose: exhaustive parser-recovery test for malformed `__has_embed` expressions and parameters. Important symbols/configuration: missing parens, bad filenames, unknown namespaces, malformed `limit/offset/prefix/suffix/if_empty`, negative values, empty filenames, and nested builtin misuse. Dependencies: preprocessor expression parser plus `__has_embed` sub-parser. Integration role: ensures robust diagnostics and non-crashing recovery for the new builtin. Risks: intentionally heavy on duplicate diagnostics; parser refactors can perturb counts. Study notes: this file is about error surfaces, not feature semantics.
