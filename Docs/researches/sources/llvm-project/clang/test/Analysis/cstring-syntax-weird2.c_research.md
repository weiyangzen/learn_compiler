# Research: sources/llvm-project/clang/test/Analysis/cstring-syntax-weird2.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/cstring-syntax-weird2.c`
Further no-crash coverage for abnormal `strlcpy` signatures, here using a function-pointer size parameter. Passing `foo` and `&foo` should not crash or warn.
