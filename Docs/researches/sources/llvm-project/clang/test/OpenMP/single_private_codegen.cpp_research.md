# Research: sources/llvm-project/clang/test/OpenMP/single_private_codegen.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/single_private_codegen.cpp`
IR regression for `single private` lowering in C++, including lambdas, blocks, templated code, and `-fopenmp-simd` suppression. Key symbols are template `S<T>`, `tmain`, local arrays and objects, and the `CHECK1/3/4` expectations showing that private variables are default-constructed in the single region rather than copied from outer scope, with constructors/destructors emitted in the outlined functions. Dependencies are OpenMP lowering, C++ object lifetime, blocks/lambda lowering, and `FileCheck`; integration-wise it validates private storage creation, duplicate private-list tolerance, and end-of-single barrier generation. Risks are constructor/destructor placement and capture ABI differences across host/lambda/block modes; study the outlined function locals, especially the array default-construction loops.
