# Research: sources/llvm-project/clang/test/CodeGen/arm64-aapcs-arguments.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-aapcs-arguments.c`
Purpose: AArch64 AAPCS argument-lowering test for 16-byte alignment, HFAs, large aligned aggregates, integer extension rules, and `__fp16`/HFA-of-`__fp16`. `test1`/`test2` verify NGRN even-register rounding for 16-byte-aligned args, `test3`/`test4` check stack coercions for HFAs versus already-well-aligned vector aggregates, and `test_half`/`test_half_hfa` confirm ACLE/AAPCS treatment of half types.

Dependencies/integration: runs freestanding with `+neon` and `-target-abi aapcs`. Study note: the most important nuance is that Clang sometimes coerces HFAs to packed array types to avoid holes on the stack, but deliberately keeps sufficiently aligned vector aggregates structurally intact.
