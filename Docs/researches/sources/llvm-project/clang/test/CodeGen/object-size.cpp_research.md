# Research: sources/llvm-project/clang/test/CodeGen/object-size.cpp

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/object-size.cpp`
Purpose: C++-specific object-size tests for base-subobject casts and member access through inheritance.  
Important symbols/configuration: `test1` with `C : A, B`, and `test2` with derived array member `B : A`; checks constant sizes versus fallback intrinsic calls.  
Dependencies/integration: C++ object model, base adjustment, and object-size analysis over subobjects.  
Risks/study notes: useful for seeing that casting to a base can reduce remaining object size.
