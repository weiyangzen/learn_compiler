# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-device_type-clause.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-device_type-clause.cpp`
Purpose: lightweight C++ parser/semantic coverage for `device_type`/`dtype`, including a dependent invalid token sequence `device_type(T::value)`. `TemplUses` enumerates accepted spellings and `Inst` forces template parsing. Integration role: confirms dependent C++ names are still rejected where only identifiers are allowed. Risk: mostly parser behavior, so not much runtime-semantic coverage here.
