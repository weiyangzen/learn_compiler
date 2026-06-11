# Research: sources/llvm-project/clang/test/Analysis/ctu/Inputs/lookup-name-with-space.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/lookup-name-with-space.cpp`
Support TU for CTU index parsing where the USR itself contains spaces from lambda conversion operators. Constructor `G()` creates two overload-resolved lambda-to-function-pointer conversions; study note: the test guards against parsers that split externalDefMap entries at the first space instead of by USR length.
