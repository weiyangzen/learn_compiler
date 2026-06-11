# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-this-cxx11.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-this-cxx11.cpp`
Purpose: compares two source forms that both depend on `this` inside trailing-return `decltype`. `A::f` uses implicit member access `b.f<U>()`, while `A::g` uses explicit `this->b.f<U>()`; `main` forces instantiation of both. Integration role: ensures unresolved-name mangling preserves the original source form. Risk: semantic equivalence does not imply mangling equivalence here.
