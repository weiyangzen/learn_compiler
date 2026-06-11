# Research: sources/llvm-project/clang/test/SemaCXX/typeid-ref.cpp

Source group: `group-006079-b9aa16f958c5`
Grouped report: `Docs/researches/groups/group-006079-b9aa16f958c5_research.md`

## `sources/llvm-project/clang/test/SemaCXX/typeid-ref.cpp`
Small codegen-oriented test ensuring `typeid(X&)` emits RTTI for `X` under an Itanium ABI triple. The `FileCheck` patterns specifically look for generated `_ZTI1X` and `_ZTS1X` globals after `-emit-llvm`. Integration role is confirming that reference operands to `typeid` still materialize the pointee/class RTTI objects correctly in IR. Risk is ABI/codegen drift rather than semantic parsing.
