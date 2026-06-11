# Research: sources/llvm-project/clang/test/CodeGen/varargs-with-nonzero-default-address-space.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/varargs-with-nonzero-default-address-space.c`
Purpose: tests varargs lowering when the default address space is nonzero, here SPIR-V/CUDA device-style `addrspace(4)`. `testva` uses `va_start`, `va_arg`, `va_copy`, and `va_end` on a struct and an `int`; risk is calling generic-pointer vararg intrinsics or misaligning arg loads in nonzero addrspaces.
