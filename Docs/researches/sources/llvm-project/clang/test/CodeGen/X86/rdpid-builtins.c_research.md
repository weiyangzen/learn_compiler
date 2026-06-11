# Research: sources/llvm-project/clang/test/CodeGen/X86/rdpid-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/rdpid-builtins.c`
Purpose: validates `_rdpid_u32` lowers to `llvm.x86.rdpid` with `+rdpid`. Important symbols are minimal: one function and one intrinsic call. Integration role: direct builtin coverage for a newer x86 instruction. Risk/study note: no target-width variants or diagnostics are covered here.
