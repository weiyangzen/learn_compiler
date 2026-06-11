# Research: sources/llvm-project/clang/test/DebugInfo/CXX/thunk.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/thunk.cpp`
Comprehensive thunk-flag test for MS and Itanium ABIs across multiple inheritance, covariant returns, visibility, anonymous namespaces, large return objects, virtual bases, member-function pointers, and explicit Itanium this-adjustor thunks. The invariant is that thunk `DISubprogram`s carry `DIFlagThunk` (and often `DIFlagArtificial`) plus valid locations; this file is central for ABI-generated function debug metadata.
