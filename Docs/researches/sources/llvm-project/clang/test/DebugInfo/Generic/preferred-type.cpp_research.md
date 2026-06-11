# Research: sources/llvm-project/clang/test/DebugInfo/Generic/preferred-type.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/preferred-type.cpp`
Purpose: checks `[[clang::preferred_type(E)]]` on a bitfield causes the member debug type to reference the enum type rather than raw `unsigned`. Important symbols are `A::E` and bitfield `b`. Integration is preferred-type attribute lowering into member `baseType`; risk is attribute being ignored in debug-only paths.
