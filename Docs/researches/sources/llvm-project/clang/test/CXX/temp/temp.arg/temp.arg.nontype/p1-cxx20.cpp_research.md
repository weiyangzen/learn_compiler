# Research: sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.nontype/p1-cxx20.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.nontype/p1-cxx20.cpp`
- Purpose: C++20 positive test for class-type NTTPs and CTAD in template arguments.
- Key symbols: `CTAD::A`, alias `DeducedA`, `B<const char[N]>`, and `str<"hello world">()`. Integration role is modern NTTP support with deduced class template arguments; risk/study: type identity of deduced NTTP objects is the main observable.
