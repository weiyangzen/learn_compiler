# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_qshr.c

Source group: `group-005162-bafc4708abf9`
Grouped report: `Docs/researches/groups/group-005162-bafc4708abf9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_qshr.c`
Purpose: codegen coverage for saturating shift-right narrow x2 intrinsics without rounding: `svqshrn` and `svqshrun`, with signed/unsigned source and destination combinations. It also checks multiple width transitions, not just 16-to-8.

Important symbols/configuration: same `ATTR` and four-part `SVE_ACLE_FUNC` pattern as the rounded file. Test wrappers cover `s16->s8`, `s32->s16`, `u16->u8`, `u32->u16`, and signed-to-unsigned narrowing via `sqshrun`, with immediate shifts `8` or `16`, mapping to `llvm.aarch64.sve.{s,u}qshrn.x2` and `sqshrun.x2`.

Dependencies/integration: depends on tuple types like `svint32x2_t` and on Clang’s ability to lower those into two scalable vectors in IR. It complements the rounded variant by exercising the same ABI path with different intrinsic IDs.

Risks/study notes: this file is mostly a matrix-expansion test. The strongest signal is which source/destination type pairs share frontend plumbing and which intrinsic names differ only by signedness or rounding behavior.
