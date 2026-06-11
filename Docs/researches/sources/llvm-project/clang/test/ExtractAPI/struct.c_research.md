# Research: sources/llvm-project/clang/test/ExtractAPI/struct.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/struct.c`
C struct extraction test with field membership and doc comments. It verifies `Color` as `c.struct`, `Red/Green/Blue/Alpha` as instance properties, top-level and field-level docs, and `memberOf` edges for each field. Risk: doc-comment attachment to the immediately following field (`Alpha`) is part of the visible contract.
