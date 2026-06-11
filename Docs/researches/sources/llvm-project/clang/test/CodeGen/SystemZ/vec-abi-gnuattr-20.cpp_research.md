# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-20.cpp

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-20.cpp`
- Purpose: C++ positive test that a globally visible object with an inherited vector member exposes the ABI.
- Important symbols/config: `Base` contains protected `v4i32 v`; `C` derives from `Base`, initializes `v` in constructor, and global `C Obj;` triggers the flag.
- Dependencies/integration: validates C++ class/base traversal rather than plain C struct fields.
- Risks/study notes: important for C++ object graphs; if only direct class fields were scanned, inherited vector state would be missed.
