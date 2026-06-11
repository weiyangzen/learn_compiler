# Research: sources/llvm-project/clang/test/Parser/friend-concept.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/friend-concept.cpp`
- Purpose: ensures concept declarations cannot appear as friends or in class scope where disallowed.
- Key details: various permutations of `friend concept` and `concept friend` produce either “friend declaration cannot be a concept” or parse errors; a bare `concept fooable;` inside the class is also rejected for scope reasons.
- Integration/risk/study notes: grammar/semantic boundary test for C++20 concepts.
