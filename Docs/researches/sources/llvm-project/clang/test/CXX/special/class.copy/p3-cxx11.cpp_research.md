# Research: sources/llvm-project/clang/test/CXX/special/class.copy/p3-cxx11.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/special/class.copy/p3-cxx11.cpp`
- Purpose: `-verify` test for move construction in returns and throws when copy constructor is inaccessible or deleted, across C++11/20/23 with exceptions enabled.
- Key symbols: `class X` with private copy and public move, `return_by_move`, `throw_move_only`, and `PR10142::X` with deleted copy used in direct and templated throw sites. Integration role is copy-elision / move-selection semantic coverage in exception and return paths; risk/study: thrown lvalues still need copyability in some cases, and template instantiation notes must point at the right specialization.
