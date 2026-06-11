# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-operator-call.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-operator-call.cpp`
Purpose: verify virtual operator calls are dispatched correctly. In `f(A a, A *ap)`, unary `-a` is a direct nonvirtual call on the by-value object, while `-*ap` is an indirect virtual call through the vtable. It is a small operator-syntax sanity test.
