# Research: sources/llvm-project/clang/test/ExtractAPI/macro_undefined.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/macro_undefined.c`
Tests macro-related API extraction when a macro generates function declarations and is later undefined, including `#undef` of an unknown macro. Expected output contains generated functions `foo` and `bar` plus macro `HELLO`, but no crash or stale symbol from `FUNC_GEN`; Objective-C language mode affects symbol kind prefixes. Study note: this is both a preprocessor-lifetime and resilience test.
