# Research: sources/llvm-project/clang/test/Analysis/zero-size-non-pod-array.cpp

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/zero-size-non-pod-array.cpp`
- `Purpose:` Tests analyzer treatment of zero-sized arrays with non-trivial element types.
- `Key symbols/config:` `S` counts constructor/destructor calls; cases cover stack/heap arrays, multidimensional arrays, lambdas, captures, structured bindings, and zero-sized array members.
- `Dependencies/integration:` Runs in both C++11 and C++17; some cases are gated by language mode.
- `Risks/study notes:` The file explicitly documents current limitations around lambda-capture temporaries and capture of unrelated uninitialized scalars.
