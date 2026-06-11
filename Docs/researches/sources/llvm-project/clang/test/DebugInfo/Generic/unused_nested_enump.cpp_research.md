# Research: sources/llvm-project/clang/test/DebugInfo/Generic/unused_nested_enump.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/unused_nested_enump.cpp`
Purpose: checks `unused-types` also retains an unused anonymous nested enum inside a used struct, but limited mode does not. Important symbols are `Type`, nested enumerator `Unused`, and local `t`. Integration is nested-type retention tied to enclosing used types; risk is subtle retention-policy bugs.
