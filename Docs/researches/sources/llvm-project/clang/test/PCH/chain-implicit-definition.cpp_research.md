# Research: sources/llvm-project/clang/test/PCH/chain-implicit-definition.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/chain-implicit-definition.cpp`
Purpose: regression where an implicit virtual destructor definition needed after PCH chaining was previously lost. Important symbols are base `A`, derived `B` with key function `virt()`, further derived `C` requiring `~B()`, and `foo()` instantiating `C`. Dependencies/integration: implicit special member generation state across chained PCHs and vtable/key-function rules. Risk/study note: subtle because codegen/vtable placement can mask the bug.
