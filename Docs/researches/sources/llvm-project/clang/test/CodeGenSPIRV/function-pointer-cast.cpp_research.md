# Research: sources/llvm-project/clang/test/CodeGenSPIRV/function-pointer-cast.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/function-pointer-cast.cpp`
- Purpose: Checks function-pointer-to-`void*` and reverse casts on `spirv64-intel`, where program address space is non-default.
- Important symbols/config: `foo`, `test_func_to_void_ptr`, `test_void_ptr_to_func`, C-style and `reinterpret_cast`; expects explicit `addrspacecast` between AS9 function pointers and AS4 generic pointers.
- Dependencies/integration/risk: Covers address-space-aware C++ cast semantics for Intel SPIR-V targets. Risk is silently dropping required casts and generating invalid pointer types.
