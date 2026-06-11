# Research: sources/llvm-project/clang/test/CodeGen/AArch64/ls64-inline-asm.c

Source group: `group-005106-2229b1e8f664`
Grouped report: `Docs/researches/groups/group-005106-2229b1e8f664_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/ls64-inline-asm.c`
- Purpose: tests inline-asm lowering for LS64 instructions `ld64b` and `st64b`, including passing/returning 512-bit aggregate values through inline asm operands.
- Important symbols/configuration: `struct foo { unsigned long long x[8]; }`; functions `load`, `store`, `store2`; run line enables `-target-feature +ls64 -O1`.
- Dependencies: relies on LLVM representing the aggregate as `i512` for asm operands/results and on TBAA metadata for `store2`; memory clobber `"memory"` is part of the contract.
- Integration role: complements ACLE intrinsic tests by proving raw inline asm can move 64-byte values through the frontend’s aggregate lowering path.
- Risks: extremely sensitive to optimizer SROA behavior, aggregate ABI lowering, and exact source-location metadata IDs `!srcloc`; `store2` especially depends on a particular scalarization/repacking pattern into `i512`.
- Study notes: `store2` is the most informative case because it shows how a sparse set of `int` loads is sign-extended to `i64`, zero-extended into `i512`, then packed by shifts/ors before the asm call.
