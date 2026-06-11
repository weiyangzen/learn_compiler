# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-safety-dangling-global.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-dangling-global.cpp`
- Purpose: tests escapes of stack addresses into globals and static storage.
- Important symbols/config: globals `global`, `global_backup`; `ObjWithStaticField::static_field`; functions cover direct store, store-then-clear, and side-effect indirection.
- Dependencies/integration: global/static escape analysis only; no STL requirements.
- Risks/study notes: comment highlights a known miss when the escape is hidden through `save_global()`; the inlined version is used as the positive control.
