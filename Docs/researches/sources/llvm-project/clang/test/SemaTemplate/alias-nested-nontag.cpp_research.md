# Research: sources/llvm-project/clang/test/SemaTemplate/alias-nested-nontag.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/alias-nested-nontag.cpp`
Negative parser/Sema test for attempting nested-name lookup through an alias template instantiation that resolves to a non-class type. `Id<int>::U::V` is rejected because `Id<int>` is just `int` and therefore has no members. Integration-wise this guards alias desugaring before nested-name semantic checks.
