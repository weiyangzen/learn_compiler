# Research: sources/llvm-project/clang/test/CodeGenCXX/weak-external.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/weak-external.cpp`
Purpose: regression coverage for weak/external symbol handling around extern templates and constant-evaluated addresses of weak objects/member functions. Important symbols are the libc++-style `std::runtime_error` sketch, `not_weak_on_first::func`, weak variable `constant_eval::a`, weak member `X::f`, and the checked global initializers. Dependencies are weak symbol semantics, extern templates, constant evaluation, and EH codegen for the throw site. Risk/study note: the subtle part is that Clang must emit runtime null tests for weak addresses in initializers rather than folding them away.
