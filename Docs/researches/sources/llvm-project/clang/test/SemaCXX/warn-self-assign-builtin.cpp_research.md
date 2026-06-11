# Research: sources/llvm-project/clang/test/SemaCXX/warn-self-assign-builtin.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-self-assign-builtin.cpp`
Purpose: tests `-Wself-assign` on builtin/scalar assignments and selective compound ops. Important exclusions are macro-produced syntax, casts used to silence, volatile lvalues, and unevaluated contexts where a different warning is expected; integration is syntactic/semantic self-assignment detection plus a helpful member-suggestion case in `Foo::setA`.
