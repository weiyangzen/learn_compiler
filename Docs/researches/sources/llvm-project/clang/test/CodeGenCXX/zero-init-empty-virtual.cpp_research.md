# Research: sources/llvm-project/clang/test/CodeGenCXX/zero-init-empty-virtual.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/zero-init-empty-virtual.cpp`
Purpose: verify zero-initialization behavior for objects involving virtual bases and polymorphic bases in globals, ensuring vptr-containing objects are not incorrectly zeroed. Important symbols are `polymorphic_base`, `Empty`, `derived_virtual`, `derived`, and globals `g_holder1`-`g_holder3`. Dependencies are global constant initialization and object-layout awareness. Study note: the interesting contrast is that `derived_virtual` can still be `zeroinitializer`, while polymorphic objects need explicit vptr constants.
