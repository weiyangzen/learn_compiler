# Research: sources/llvm-project/clang/test/ExtractAPI/union.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/union.c`
Union extraction analogue to the struct test. It checks union symbol `Union`, instance properties `a` and `b`, doc comments on both the union and fields, and `memberOf` relationships. Risk: field docs on unions share the same attachment path as struct fields, so this guards that code path too.
