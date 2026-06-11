# Research: sources/llvm-project/clang/test/CodeGen/microsoft-no-common-align.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/microsoft-no-common-align.c`
Purpose: tests `-fcommon` interaction with Windows global alignment. Key symbols/config: oversized vector-aligned type `TooLargeAlignment`, normal vector type, pointer global, and expectation that over-aligned object becomes a real `global` while ordinary cases stay `common`; integration role is common-symbol emission policy coverage; study note is common linkage cannot represent every alignment requirement.
