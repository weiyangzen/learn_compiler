# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ref-qualifiers.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ref-qualifiers.cpp`
Purpose: Itanium C++11 test for ref-qualified member functions and member-function-pointer/template types. `X::f`, `X::g`, and `X::h` check direct symbol spellings for `&`, `&&`, and `const &&`; free functions `f` and `g` check the corresponding type encodings. Integration role: protects a small but ABI-relevant extension to function types. Good study file for the `R`/`O`/`K` qualifiers in mangled output.
