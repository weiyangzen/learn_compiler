# Research: sources/llvm-project/clang/test/CodeGenCXX/typeid-with-address-space.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/typeid-with-address-space.cpp`
Purpose: verify `typeid` codegen plus exception paths on AMDGPU/SPIR-V targets with address-space-qualified RTTI and personalities. Globals `int_ti`, `A_ti`, `c_ti`, `d_ti`, `a_ti`, `A10_c_ti`, and function `f()` test constant RTTI references, dynamic `typeid(a)`, and null dereference throwing via `__cxa_bad_typeid`. Risk area is mixing C++ EH ABI state with nonzero default pointer address spaces.
