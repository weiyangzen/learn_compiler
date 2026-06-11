# Research: sources/llvm-project/clang/test/CIR/CodeGen/cxx23-explicit-object-member.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx23-explicit-object-member.cpp`
Exercises C++23 explicit-object member functions, showing that `self` is a real AST parameter with no implicit `this`, while ordinary members still prepend `this`. The key study point is the `_ZNH...` mangling and the local-decl-map correctness for `self.base`; risk is misrouting explicit-object methods through implicit-`this` codepaths.
