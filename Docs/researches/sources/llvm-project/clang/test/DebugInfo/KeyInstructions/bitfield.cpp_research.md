# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/bitfield.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/bitfield.cpp`
Purpose: checks bitfield assignment codegen gets key-instruction ranks on the bitfield compose/store pair. Important symbols are `struct S { int a:3; }` and `foo(int x, S s)`. Integration is a special record-assignment lowering path; risk is bitfield codegen changes.
