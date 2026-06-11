# Research: sources/llvm-project/clang/test/SemaTemplate/missing-typename.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/missing-typename.cpp`
Tests diagnostics when dependent type names are used without `typename`, including MSVC compatibility warnings vs normal errors. Key cases are casts like `(BASE_CLASS::BASE_VALUE &)rValue`, chained dependent calls in `special_position_wrapper`, and ambiguous parses in `PR8446_3`; dependencies are `-fms-compatibility` and C++11. Study note: this file is mostly about producing the right recovery path and message, not accepting the code.
