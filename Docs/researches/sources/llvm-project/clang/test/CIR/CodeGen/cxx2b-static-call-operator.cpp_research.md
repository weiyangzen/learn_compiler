# Research: sources/llvm-project/clang/test/CIR/CodeGen/cxx2b-static-call-operator.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx2b-static-call-operator.cpp`
Covers C++23 static `operator()` and `operator[]`, including named objects, temporaries, returned temporaries, qualified calls, member-call syntax, and static lambdas. The integration role is to ensure these are emitted as ordinary static calls with no `this` argument while still preserving side effects of the object expression; the main risk is dispatcher confusion between operator-call and member-call lowering paths.
