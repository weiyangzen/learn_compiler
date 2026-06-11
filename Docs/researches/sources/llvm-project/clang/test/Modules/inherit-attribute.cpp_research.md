# Research: sources/llvm-project/clang/test/Modules/inherit-attribute.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/inherit-attribute.cpp`
Purpose/role: ensures imported class redeclarations preserve inherited MS inheritance attributes. Important symbols/configuration: Windows triple, `MSInheritanceAttr`, headers `b.h` and `c.h`, forward declaration `class Foo; Foo f;`, and AST dump checks for imported / inherited attribute states. Dependencies/integration: `%S/Inputs/inherit-attribute` with local submodule visibility. Risks/study notes: attribute merging across visible/imported redecls is easy to break in deserialization.
