# Research: sources/llvm-project/clang/test/Preprocessor/include-next.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/include-next.c`
Purpose: exercises `#include_next` in primary source and nested headers, including warnings and correctness of which `bar.h` is chosen. Important symbols/configuration: `TEST=1/2/3`, `foo.h`, `bar.h`, warning expectations for primary source and absolute/relative-found file. Dependencies: header search stack and include-next semantics. Integration role: protects a notoriously tricky directive used by wrapper headers. Risks: search-order behavior can regress with path canonicalization changes. Study notes: `TEST=3` covers file found relative to primary source or absolute path.
