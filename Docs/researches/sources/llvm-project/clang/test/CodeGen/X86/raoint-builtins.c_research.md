# Research: sources/llvm-project/clang/test/CodeGen/X86/raoint-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/raoint-builtins.c`
Purpose: validates RAO-INT atomic read-modify-write intrinsics from `<x86gprintrin.h>`. Important symbols are `_aadd`, `_aand`, `_aor`, `_axor` in 32-bit and, conditionally, 64-bit forms, each lowering to matching `llvm.x86.*` intrinsics. Integration role: ensures these GPR-oriented intrinsics are exposed with the right pointer/value signatures under `+raoint`. Risk/study note: the test does not inspect memory ordering in IR, only intrinsic selection.
