# Research: sources/llvm-project/clang/test/Driver/ps4-ps5-analyzer-defaults.cpp

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/ps4-ps5-analyzer-defaults.cpp`
Purpose: checks default static-analyzer checker sets for PS4 and PS5. Important expectations are enabled groups `core`, `cplusplus`, `deadcode`, `nullability`, `unix`, with explicit disables for `unix.API` and `unix.Vfork`, and absence of `osx`/`security`. Integration role: platform-specific analyzer default policy regression test. Risk/study note: changes in analyzer defaults can easily leak here even if the driver code is otherwise correct.
