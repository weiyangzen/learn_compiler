# Research: sources/llvm-project/clang/test/CodeGenCXX/try-catch-with-address-space.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/try-catch-with-address-space.cpp`
AMDGPU/SPIR-V EH test ensuring catch typeinfo and `llvm.eh.typeid.for` use the correct address-space-cast form for both object and array-reference catches. The visible types are `X` and `char const(&)[4]`. The failure mode is mismatched RTTI address space in generated EH tables/calls.
