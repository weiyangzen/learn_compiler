# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1y-deduced-return-type.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-deduced-return-type.cpp`
C++14 deduced-return-type regression for lambdas returned from functions, global initialization of closure objects, and templates accepting pointers to those closures. Key symbols are `f`, `x`, `g`, `h`, `i`, `j`, and `z`; the risk is incorrect materialization or mangling of deduced closure-return types.
