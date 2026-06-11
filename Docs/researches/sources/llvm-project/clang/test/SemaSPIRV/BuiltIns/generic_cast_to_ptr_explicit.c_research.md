# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/generic_cast_to_ptr_explicit.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/generic_cast_to_ptr_explicit.c`
Purpose: validates the OpenCL/SYCL SPIR-V builtin `__builtin_spirv_generic_cast_to_ptr_explicit`. Important symbols: pointer parameter `p`, local-address-space pointer case, bad flag value `14`. Dependencies: runs on `spirv64` SYCL device and OpenCL `spirv64/32` modes. Integration role: enforces exact two-argument arity, valid storage-class flag values, and requirement that the first arg is a generic-AS pointer. Risks: builtin semantics are ABI-relevant; wrong acceptance would hide illegal address-space casts. Study notes: this file is one of the few explicitly checking generic address space semantics for SPIR-V builtins.
