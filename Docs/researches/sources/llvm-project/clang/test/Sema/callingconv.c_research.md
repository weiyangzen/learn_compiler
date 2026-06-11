# Research: sources/llvm-project/clang/test/Sema/callingconv.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/callingconv.c`
Purpose: main i386 calling-convention semantic suite covering `fastcall`, `stdcall`, `thiscall`, `cdecl`, `pcs`, AArch64 PCS attributes on the wrong target, AMDGPU/SYCL kernel attrs, typedef redeclarations, builtin functions, and function-pointer compatibility. Dependencies/config: i386, optionally with MS compatibility. Integration role: broad attribute validation and function-type compatibility coverage. Risk/study note: this file mixes hard errors, target-unsupported warnings, and variadic-function restrictions, so reading by attribute family is easiest.
