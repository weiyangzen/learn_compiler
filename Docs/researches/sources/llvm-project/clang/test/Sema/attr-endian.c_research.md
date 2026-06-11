# Research: sources/llvm-project/clang/test/Sema/attr-endian.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-endian.c`
Purpose: single negative test ensuring unsupported `endian` is diagnosed as an unknown attribute. Integration role: keeps Clang from silently accepting a non-implemented spelling. Study note: there is no target gating here; the expectation is unconditional ignore-warning.
