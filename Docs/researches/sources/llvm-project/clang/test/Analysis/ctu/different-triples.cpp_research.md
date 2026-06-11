# Research: sources/llvm-project/clang/test/Analysis/ctu/different-triples.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/different-triples.cpp`
Checks target-triple compatibility for imported ASTs. It builds an x86_64 AST then analyzes a PowerPC64 TU with `-Werror=ctu`, so the mismatch is promoted to an error at the call to `f(5)`.
