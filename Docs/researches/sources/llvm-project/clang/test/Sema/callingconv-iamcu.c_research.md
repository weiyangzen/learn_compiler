# Research: sources/llvm-project/clang/test/Sema/callingconv-iamcu.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/callingconv-iamcu.c`
Purpose: calling-convention diagnostics on the Intel IAMCU target, where several x86/ARM-related conventions are unsupported. It checks warnings for `fastcall`, `stdcall`, `thiscall`, `pcs`, `intel_ocl_bicc`, invalid attribute arguments, and misuse on non-functions. Integration role: target-specific attribute availability and validation. Study note: unlike plain i386 tests, many cases warn because the syntax is recognized but semantically unsupported on this target.
