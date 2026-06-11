# Research: sources/llvm-project/clang/test/CodeGen/AArch64/inline-asm-p-constraint.c

Source group: `group-005106-2229b1e8f664`
Grouped report: `Docs/researches/groups/group-005106-2229b1e8f664_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/inline-asm-p-constraint.c`
- Purpose: ensures AArch64 inline asm constraint `"p"` is normalized to register form in emitted LLVM IR for `%a` address formatting.
- Important symbols/configuration: single function `foo(void *ptr)` with `asm volatile("prfm pldl1keep, %a0" : : "p"(ptr));`.
- Dependencies: `%clang_cc1 -emit-llvm -triple aarch64-linux-gnu`; checked with `FileCheck`.
- Integration role: guards the frontend constraint lowering path so LLVM IR uses `"r"` instead of preserving a target-specific `"p"` constraint string.
- Risks: highly syntax-sensitive; even harmless asm printer or constraint canonicalization changes can invalidate the exact `CHECK`/`CHECK-NOT` pair.
- Study notes: the test distinguishes source-level accepted constraint syntax from IR-level operand constraint representation.
