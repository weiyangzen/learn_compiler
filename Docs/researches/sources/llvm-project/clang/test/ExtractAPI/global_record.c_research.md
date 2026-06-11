# Research: sources/llvm-project/clang/test/ExtractAPI/global_record.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/global_record.c`
Tests top-level C symbol extraction with a global variable, documented function, and an unavailable variable that must be omitted. Important checks are `num`, `add`, preservation of doc-comment lines and parameter declarations, module naming from `--product-name=GlobalRecord`, and absence of `unavailable` in output. Study note: this is both an API-surface filter test and a documentation serialization test.
