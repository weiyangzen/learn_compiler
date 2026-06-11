# Research: sources/llvm-project/clang/test/Index/Inputs/reparse-instantiate.h

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/reparse-instantiate.h`
Template-instantiation fixture with forward-declared `S`, generic `c(T)`, and specialization `S<int>` calling `c(&S<int>::b)`. It exercises reparsing around member pointer instantiation inside a specialized class.
