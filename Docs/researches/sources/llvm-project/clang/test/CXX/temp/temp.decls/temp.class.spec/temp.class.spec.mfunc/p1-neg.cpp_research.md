# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class.spec/temp.class.spec.mfunc/p1-neg.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class.spec/temp.class.spec.mfunc/p1-neg.cpp`
- Purpose: negative test for out-of-line member definitions attached to the wrong class template partial specialization.
- Key symbols: primary `A`, partial `A<T*,2>`, explicit specialization `A<int,1>`, and invalid definitions `A<T*,2>::f0` / `A<T,N>::f1`. Integration role is template-parameter matching for out-of-line member definitions; risk/study: diagnostics should explain the definition does not name an existing class specialization member.
