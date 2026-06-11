# Research: sources/llvm-project/clang/test/CodeGenCXX/amdgpu-barrier-typeinfo.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/amdgpu-barrier-typeinfo.cpp`
- Purpose: Verifies RTTI emission for AMDGPU builtin type `__amdgpu_named_workgroup_barrier_t`.
- Key points: `typeid(__amdgpu_named_workgroup_barrier_t)` must emit a type name symbol and a `__fundamental_type_info` object. Study note: this file treats the target builtin as a fundamental C++ type for RTTI purposes.
