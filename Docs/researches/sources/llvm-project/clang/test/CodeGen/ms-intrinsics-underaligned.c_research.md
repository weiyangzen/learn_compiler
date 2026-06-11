# Research: sources/llvm-project/clang/test/CodeGen/ms-intrinsics-underaligned.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-intrinsics-underaligned.c`
Purpose: regression for natural alignment on Interlocked intrinsics even when fields come from a packed struct. Packed `X` gives members ABI alignment 1, but `_InterlockedExchange*`, `_InterlockedCompareExchange*`, and AArch64 `_InterlockedAdd*` must still emit alignments 1/2/4/8 matching operation width. Integration role is atomic alignment derivation; risk is illegal or pessimistic atomics on underaligned fields.
