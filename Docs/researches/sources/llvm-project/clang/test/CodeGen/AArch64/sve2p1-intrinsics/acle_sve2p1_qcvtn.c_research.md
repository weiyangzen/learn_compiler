# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_qcvtn.c

Source group: `group-005159-ad1d4447f4a7`
Grouped report: `Docs/researches/groups/group-005159-ad1d4447f4a7_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_qcvtn.c`
- Purpose: tests saturating narrowing “x2” conversions from two source vectors packed into one narrower result.
- Important symbols/config: `SVE_ACLE_FUNC(A1,A2,A3,A4)` supports overloaded forms; functions cover signed->signed, unsigned->unsigned, and signed->unsigned narrowing from 32 to 16 bits.
- Dependencies: `arm_sve.h`; intrinsics `sqcvtn.x2`, `uqcvtn.x2`, and `sqcvtun.x2`.
- Integration role: validates tuple-like SVE ACLE aggregate arguments (`svint32x2_t`, `svuint32x2_t`) are coerced into two LLVM vector operands for the intrinsic call.
- Risks: only one source/destination width combination is present; no immediate arguments or boundary data behavior is checked.
- Study notes: useful for studying how ACLE tuple vector types are ABI-lowered in IR (`ZN_COERCE0/1`).
