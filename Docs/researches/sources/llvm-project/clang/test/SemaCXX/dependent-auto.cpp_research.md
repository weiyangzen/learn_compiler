# Research: sources/llvm-project/clang/test/SemaCXX/dependent-auto.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dependent-auto.cpp`
Purpose: checks `auto` deduction in dependent contexts: parenthesized declarators, dependent initializers, `new auto`, and multi-declarator consistency. Key symbols are `only<T>`, variadic `f`, `h`, `PR9276`, and `NoRepeatedDiagnostic`; C++11 only. Integration role: guards template-instantiation-time `auto` deduction and deduplication of repeated diagnostics; risk is duplicate noise or incorrect dependent type deduction.
