# Research: sources/llvm-project/clang/test/Misc/serialized-diags-empty-filename.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/serialized-diags-empty-filename.c`
Regression for serialized diagnostics when preprocessor filename is empty (`# 1 "" 1`); invalid declaration forces an error. Depends on diagnostic reader preserving blank filename fields. Risk/study: edge case is metadata encoding, not parsing of source.
