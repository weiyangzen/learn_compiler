# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.static/p1-inst.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.static/p1-inst.cpp`
- Purpose: static data member instantiation test for out-of-line definitions with ill-formed initializers.
- Key symbols: `X<T>::value = 17`, probe types `InitOkay`, `CannotInit`, and functions referencing `X<int>`, `X<float>`, `X<InitOkay>`, `X<CannotInit>`. Integration role is deferred instantiation of static data members and when invalid conversion is diagnosed; risk/study: `sizeof(X<CannotInit>::value)` is okay because it need not instantiate the initializer.
