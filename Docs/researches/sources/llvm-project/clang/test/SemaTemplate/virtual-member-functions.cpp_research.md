# Research: sources/llvm-project/clang/test/SemaTemplate/virtual-member-functions.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/virtual-member-functions.cpp`
Purpose: broad regression suite for template instantiation triggered by virtual functions, ctors/dtors, vtable emission, deleted/inaccessible destructors, and incomplete types across Itanium/MS ABIs. Symbols include `PR5557`, `Base`/`Derived`, `HasOutOfLineKey`, `PR7114`, and `avoid_using_vtable`/`vtable_uses_incomplete`. Risks/study: implicit key-function/vtable emission can instantiate unexpected code paths, especially destructors and incomplete member types.
