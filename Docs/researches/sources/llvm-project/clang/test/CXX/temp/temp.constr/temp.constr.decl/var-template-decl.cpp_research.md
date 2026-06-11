# Research: sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.decl/var-template-decl.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.decl/var-template-decl.cpp`
- Purpose: redeclaration matching for constrained variable templates.
- Key symbols: `nodiag::B::A` and `diag::B::A` with matching vs inverted requires clauses. Integration role is the variable-template analogue of the function/class tests; risk/study: even simple boolean negation changes declaration identity.
