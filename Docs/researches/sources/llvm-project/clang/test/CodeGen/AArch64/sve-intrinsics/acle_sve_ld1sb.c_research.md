# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1sb.c

Source group: `group-005130-8482d5ae89a8`
Grouped report: `Docs/researches/groups/group-005130-8482d5ae89a8_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1sb.c`
- Purpose: CodeGen test for SVE ACLE `svld1sb*` intrinsics, checking that signed byte loads lower to the expected LLVM IR for scalar-base, `vnum`, and gather forms.
- Important configuration: `RUN:` lines exercise C and C++, with and without `SVE_OVERLOADED_FORMS`, under `+sve`; plain assembly emission is also checked under `+sve` and `+sme`. `MODE_ATTR` becomes `__arm_streaming` only when `__ARM_FEATURE_SME` is defined.
- Important symbols: `SVE_ACLE_FUNC` abstracts overloaded vs non-overloaded ACLE names. Test functions cover `svld1sb_{s16,s32,s64,u16,u32,u64}`, `*_vnum_*`, and many `gather` variants using base vectors, scalar offsets, and vector offsets.
- Dependencies and lowering patterns: Includes `<arm_sve.h>` and checks IR against `llvm.aarch64.sve.convert.from.svbool.*`, `llvm.masked.load.*`, `llvm.vscale.i64`, and SVE gather intrinsics such as `llvm.aarch64.sve.ld1.gather.scalar.offset.*`, `...gather.sxtw.*`, and `...gather.uxtw.*`.
- Integration role: Validates Clang’s ACLE builtin selection and LLVM IR emission for signed-byte widening loads on AArch64 SVE, including mangled C++ spellings and macro-selected overloaded entry points.
- Risks: Unsigned destination forms (`u16/u32/u64`) still use `sext`, which is correct for “load signed byte and widen” but easy to misread as a bug. `vnum` addressing is byte-based via `vscale`-derived offsets, so element-count assumptions can be wrong if reading casually. Gather coverage is excluded under `__ARM_FEATURE_SME`, so SME-specific gather lowering is not exercised here.
- Study notes: This file is a good reference for how sign-extending byte loads differ only in predicate width and final widened type, and for how 32-bit offset gathers use explicit sign/zero extension intrinsics while 64-bit offset forms use the generic 64-bit gather entry points.
