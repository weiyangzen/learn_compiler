# Research: sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.decl/func-template-decl.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.decl/func-template-decl.cpp`
- Purpose: out-of-line declaration/definition matching test for constrained function templates.
- Key symbols: `diag::orig::A/B/C`, `AA::A`, and `TA<N>::A`. Integration role is namespace/member lookup plus constrained redeclaration equivalence; risk/study: an out-of-line definition without the matching requires-clause is treated as a different declaration.
