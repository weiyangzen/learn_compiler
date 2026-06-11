# Research: sources/llvm-project/clang/test/ExtractAPI/ignored-symbols.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/ignored-symbols.c`
Single ignore-list variant of the previous test. It checks that named macros and typedef `Ignored` are filtered, trailing whitespace in the ignore file is tolerated, and `NonIgnored` remains visible. Study note: this is effectively configuration-file parsing coverage for ExtractAPI’s ignore mechanism.
