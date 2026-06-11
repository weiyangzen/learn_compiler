# Research: sources/llvm-project/clang/test/Parser/cxx-template-template-recovery.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-template-template-recovery.cpp`
- Purpose: recovery when concepts or variable templates are incorrectly passed as template-template arguments.
- Key items: concepts `a::C1`, `a::b::C2`, `C3`; variable templates `V1/V2/V3`; `test<template<typename> typename C>`.
- Role / risks / notes: parser/sema should point at the original declaration kind (“not a class or alias template”) and also reject concept names in ordinary declaration positions.
