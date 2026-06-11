# Research: sources/llvm-project/clang/test/Preprocessor/pragma-captured.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/pragma-captured.c`
Purpose: checks that `#pragma clang __debug captured` survives preprocessing output in captured-statement context. Important construct is the pragma inside `test1()`. Integration role: validates pragma printing in `-E` mode. Study note: there is no semantic test of captured statements here, only preprocessor output.
