# Research: sources/llvm-project/clang/test/Index/cxx14-lambdas.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/cxx14-lambdas.cpp`
Purpose: C++14 generalized lambda capture regression for AST loading and local-symbol indexing (`ptr = &localA`, `copy = localB`). Study note: compared with the C++11 file, the key difference is that captured names become declared lambda-scope variables with their own USRs and references.
