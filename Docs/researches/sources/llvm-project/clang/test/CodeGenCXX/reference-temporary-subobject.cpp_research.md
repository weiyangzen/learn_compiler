# Research: sources/llvm-project/clang/test/CodeGenCXX/reference-temporary-subobject.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/reference-temporary-subobject.cpp`
Similar storage-class test for references bound to subobjects or bases of temporaries: the backing store is the whole object, so it must stay writable and typed as the object, not the reference type. It also explicitly guards the C++98 `skipRValueSubobjectAdjustments` path and the experimental constant interpreter, so the study focus is how CodeGen picks the materialized storage type.
