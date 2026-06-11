# Research: sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/generic_cast_to_ptr_explicit.c

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/generic_cast_to_ptr_explicit.c`
- Purpose: verifies explicit generic-pointer casts to private/global/local SPIR-V pointer spaces.
- Key items: SYCL/OpenCL dual-mode setup, `test_cast_to_private/global/local`, checks `@llvm.spv.generic.cast.to.ptr.explicit.p0/p1/p3`.
- Role/risk/study: important address-space lowering reference for SYCL/OpenCL device modes.
