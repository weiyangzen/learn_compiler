# Research: sources/llvm-project/clang/test/CodeGenCXX/control-flow-in-stmt-expr.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/control-flow-in-stmt-expr.cpp`
Stress test for GNU statement expressions in C++20 with cleanup-heavy control flow: `return`, `break`, `goto`, array and subobject initialization, lambda init-captures, lifetime extension, `new[]`, and conditional cleanups with active flags. Key helper types are `Printy`, `Printies`, and `HasTrivialABI`; the primary risk is EHStack corruption or incorrect normal-cleanup deactivation across statement-expression exits.
