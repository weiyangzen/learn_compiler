# Research: sources/llvm-project/clang/test/CodeGen/X86/lwp-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/lwp-builtins.c`
Purpose: validates AMD LWP intrinsics from `<x86intrin.h>` lower to the expected `llvm.x86.*` intrinsics with `+lwp`. Important symbols are `__llwpcb`, `__slwpcb`, `__lwpins{32,64}`, and `__lwpval{32,64}`. Integration role: ensures Clang’s builtin declarations and argument typing match backend intrinsic signatures. Risk/study note: immediate operands are fixed literals here, so range checking and alternative forms are not exercised.
