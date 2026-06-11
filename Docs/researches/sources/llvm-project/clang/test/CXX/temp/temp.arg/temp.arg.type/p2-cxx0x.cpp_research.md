# Research: sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.type/p2-cxx0x.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.type/p2-cxx0x.cpp`
- Purpose: positive C++11 test that formerly restricted local/unnamed types now work as template type arguments and function template arguments.
- Key symbols: local `struct A`, unnamed enum constant `e1`, local typedef `B`, `X<A>`, `X<B>`, and calls `f(e1)`, `f(unnamed_obj)`, `f(b)`. Integration role is modernized type-argument acceptance; risk/study: mainly historical compatibility coverage.
