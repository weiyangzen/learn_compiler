# Research: sources/llvm-project/clang/test/Refactor/LocalRename/QualifiedRename.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Refactor/LocalRename/QualifiedRename.cpp`
Purpose: tests qualified rename from `foo::A` to `bar::B`, with local namespace uses rewritten minimally and global uses fully qualified. Important symbols are namespaces `foo`, `bar`, class `A`, and the `-old-qualified-name`/`-new-qualified-name` CLI behavior. Integration role: semantic rename across namespace moves. Study note: output intentionally drops redundant qualification inside namespace `bar`.
