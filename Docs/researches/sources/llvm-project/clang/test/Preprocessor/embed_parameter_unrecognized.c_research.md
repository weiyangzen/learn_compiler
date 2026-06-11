# Research: sources/llvm-project/clang/test/Preprocessor/embed_parameter_unrecognized.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/embed_parameter_unrecognized.c`
Purpose: validates diagnostics for unknown embed parameters and recovery around them. Important symbols/configuration: `unrecognized`, `unrecognized::param`, unknown `bla(2)` before/after `limit(2)`. Dependencies: embed parameter-name parser and skip-to-end recovery. Integration role: user-facing error quality and parser robustness. Risks: easy to regress skipping logic when invalid parameters are followed by valid ones. Study notes: only one invalid-parameter diagnostic is intentionally emitted per directive.
