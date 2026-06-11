# Research: sources/llvm-project/clang/test/SemaCXX/cxx11-call-to-deleted-constructor.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx11-call-to-deleted-constructor.cpp`
Purpose: regression for deleted `initializer_list` constructor selection during assignment from braces. Important symbols are `cva::Matrix<VT,0,0>` with deleted `Matrix(initializer_list)` and `winI = { inputPreL->at() };`. Dependencies are alias templates, specialization selection, and list-assignment creating a temporary. Integration role: ensures sema diagnoses the deleted constructor chosen for the temporary rather than silently routing through another path. Study note: this is small but subtle because the deleted constructor belongs to a partial specialization, not the primary template.
