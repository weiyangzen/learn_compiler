# Research: sources/llvm-project/clang/test/CodeGenCXX/merge-all-constants-references.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/merge-all-constants-references.cpp`
A compile-only test for `-fmerge-all-constants` involving a reference member bound to a temporary aggregate via default member initializer and then passed through `Test({})`. The file’s role is to ensure constant merging does not break reference lifetime/materialization semantics; there are no explicit IR assertions.
