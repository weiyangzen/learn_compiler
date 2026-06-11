# Research: sources/llvm-project/clang/test/OpenMP/copy-gaps-5.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/copy-gaps-5.cpp`
Purpose: templated version of the hidden-padding copy-gap test. Important symbols are templates `S<C>` and `T<C>`, instantiated as `T<int> v`. Dependencies are the same gap/layout logic as `copy-gaps-4.cpp`, but through template instantiation. Integration role: verifies layout-sensitive mapping still works after template substitution and does not regress only in non-template code paths. Study note: useful for spotting differences between instantiated record layouts and direct record layouts in mapping analysis.
