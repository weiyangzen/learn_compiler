# Research: sources/llvm-project/clang/include/clang/AST/CXXInheritance.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/CXXInheritance.h`
Purpose: declarations for inheritance-path analysis, ambiguity detection, and virtual override computation in C++. Key types are `CXXBasePathElement`, `CXXBasePath`, `CXXBasePaths`, `UniqueVirtualMethod`, `OverridingMethods`, `CXXFinalOverriderMap`, and the MS inheritance-model helper predicates. Integration role: semantic analysis and layout/override computation use these structures to reason about base subobjects, access along paths, and final overriders. Risks/study notes: this API models ambiguous and even ill-formed override situations deliberately rather than rejecting them early, and flags like `FindAmbiguities`, `RecordPaths`, and `DetectVirtual` change both cost and meaning of a search.
