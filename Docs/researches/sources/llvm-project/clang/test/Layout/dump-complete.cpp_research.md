# Research: sources/llvm-project/clang/test/Layout/dump-complete.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/dump-complete.cpp`
Purpose: checks `-fdump-record-layouts-complete` prints complete layouts for instantiated/used types while omitting incomplete or unused templates. Important symbols: `a`, `b`, `c`, template `ts`, function `f()` instantiating `ts<int/double/void>`, and namespaces `gh83671`, `gh83684`. Integration: validates selection policy for complete layout dumping. Risk/study: notable that mere template presence is insufficient; instantiation/use drives output.
