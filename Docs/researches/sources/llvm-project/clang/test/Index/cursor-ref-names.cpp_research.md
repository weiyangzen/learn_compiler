# Research: sources/llvm-project/clang/test/Index/cursor-ref-names.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/cursor-ref-names.cpp`
Purpose: verifies reference-name extraction for ordinary member calls, operator syntax, explicit `operator[]` spellings, qualified template base references, and function-template refs. Study note: the important output is `SingleRefName`/`RefName` segmentation, which is subtle for operators and qualified names.
