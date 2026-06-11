# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-default-1.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-default-1.cpp`
Checks default template argument instantiation for types built from `T`, including references, arrays, function pointers, and specialization matching. Important symbols are `Def1`..`Def6`, especially invalid default `const T*` when `T` is a reference and specialization selection against substituted defaults. Integration role is regression coverage for canonicalization of substituted defaults before matching explicit specializations; risk is subtle canonical-type changes breaking expected specialization picks.
