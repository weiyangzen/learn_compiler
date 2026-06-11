# Research: sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-bottom.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-bottom.h`
Imports left/right modules and redeclares many ObjC classes/protocols/structs, plus `refers_to_C4` and `DeclaredThenLoaded`. Role is bottom of large redeclaration-merge graph. Risk/study: visibility after dependency loading is key.
