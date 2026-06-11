# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-parameters.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-parameters.cpp`
Template/member-function unused-parameter coverage with a pack-expansion case showing parameter packs are not misdiagnosed when only one pack is referenced through a nested lambda. Also verifies `[[gnu::naked]]`/`__attribute__((naked))` functions are exempt.
