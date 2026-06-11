# Research: sources/llvm-project/clang/test/Sema/ptrauth-atomic-ops.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/ptrauth-atomic-ops.c`
Extensive pointer-authentication semantic test for C11, GNU `__atomic`, and legacy `__sync` atomics. It defines address-discriminated and non-address-discriminated `__ptrauth` pointers, rejects atomics on the former, and checks normal type errors on the latter across Apple and AArch64 Linux targets with `-fptrauth-intrinsics`. High-risk integration area: ptrauth qualifiers must constrain atomic builtins without breaking ordinary type-checking.
