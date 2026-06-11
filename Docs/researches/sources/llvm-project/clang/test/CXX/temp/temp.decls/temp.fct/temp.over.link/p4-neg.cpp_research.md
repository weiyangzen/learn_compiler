# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.fct/temp.over.link/p4-neg.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.fct/temp.over.link/p4-neg.cpp`
- Purpose: negative test for function template redefinition under signature canonicalization.
- Key symbols: repeated `f0` templates differing only by parameter names, typedef spelling, or equivalent dependent return types via `MetaFun`. Integration role is template signature equivalence and ODR-style redeclaration checking; risk/study: expression canonicalization gaps are documented in comments.
