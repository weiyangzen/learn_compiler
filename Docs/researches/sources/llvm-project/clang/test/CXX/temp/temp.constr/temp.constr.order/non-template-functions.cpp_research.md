# Research: sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/non-template-functions.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/non-template-functions.cpp`
- Purpose: no-diagnostics regression for ordering between constrained non-template member functions within a class template specialization.
- Key symbols: `PR56154::C0/C0x/C00`, `A<N1,N2>::f`, and static overload `g`. Integration role is requires-clause ordering for ordinary functions after template substitution into the enclosing class; risk/study: ensures the more constrained overload wins and pointer-to-function type reflects that.
