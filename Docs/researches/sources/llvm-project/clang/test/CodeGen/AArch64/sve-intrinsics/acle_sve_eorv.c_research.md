# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_eorv.c

Source group: `group-005128-5129a7f6cb7c`
Grouped report: `Docs/researches/groups/group-005128-5129a7f6cb7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_eorv.c`
- Purpose: reduction test for `sveorv_*`, which XOR-reduces active lanes under a predicate to a scalar result.
- Important symbols/config: same ACLE naming macros and SME streaming attribute handling as neighboring tests; covers signed and unsigned element widths from 8 to 64 bits.
- Dependencies: `arm_sve.h`; LLVM reduction intrinsics `llvm.aarch64.sve.eorv.*`; narrower masks use `convert.from.svbool.*`.
- Integration role: ensures Clang selects the correct reduction intrinsic and performs the standard `svbool_t` width conversion before reduction for 16/32/64-bit element types.
- Risks: relatively small surface area, but predicate conversion remains a likely regression point; there is no floating-point or predicate reduction coverage in the visible file.
- Study notes: compared with `acle_sve_eor.c`, this file validates horizontal reduction rather than lane-wise vector results.
