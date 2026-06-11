# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-routine-construct.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-routine-construct.cpp`
Exercises printing of `#pragma acc routine` across free functions, lambdas, namespace-qualified entities, member functions, static members, and dependent template contexts. Key symbols are `Lambda`, `function`, `S`, `DepS<T>`, and `TemplFunc`; this file is important because it locks name qualification and template substitution in printed routine targets, with risks around dependent-name pretty-printing and attribute placement on lambdas versus declarations.
