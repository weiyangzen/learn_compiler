# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-unrestricted-union.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-unrestricted-union.cpp`
Checks that unrestricted unions with nontrivial members do not implicitly call inactive-member special functions in user-defined union/containing-struct special members. Key types are union `U` and struct `S`; the risk is over-generating ctor/dtor/assign work for inactive union alternatives.
