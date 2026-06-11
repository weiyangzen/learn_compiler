# Research: sources/llvm-project/clang/test/Analysis/clang-suppress/namespaces.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/clang-suppress/namespaces.cpp`
Focused namespace test for `[[clang::suppress]]`. It proves inline definitions inside an attributed namespace are suppressed, while an out-of-line member definition and a reopened namespace block without the attribute are not. Study note: namespace attributes are not “sticky” across reopenings.
