# Research: sources/llvm-project/clang/test/Analysis/cxx-uninitialized-object-inheritance.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx-uninitialized-object-inheritance.cpp`
Large inheritance matrix for `optin.cplusplus.UninitializedObject`. It exercises non-polymorphic, polymorphic, virtual, multiple, diamond, dynamic-type, and symbolic-super-region cases under pedantic and heap-allocation modes; the core risk is missing or misattributed uninitialized base-subobject fields.
