# Research: sources/llvm-project/clang/test/Analysis/std-c-library-functions-lookup.cpp

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-lookup.cpp`
Purpose: C++ lookup regression ensuring only the matching `FILE *` overload of `fread` gets a summary, not an unrelated `MyFile *` overload. Important symbols are the two overloads. Integration role is overload-sensitive summary matching.
