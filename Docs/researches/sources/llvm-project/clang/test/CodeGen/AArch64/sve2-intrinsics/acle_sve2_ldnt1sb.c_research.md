# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1sb.c

Source group: `group-005149-86bfb01b6662`
Grouped report: `Docs/researches/groups/group-005149-86bfb01b6662_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1sb.c`
- Purpose: Codegen test for SVE2 `svldnt1sb_*` non-temporal gather loads of signed bytes, covering vector-base, pointer+offset, and vector-base+scalar-offset forms.
- Important symbols/config: `SVE_ACLE_FUNC` switches between normal and overloaded ACLE spellings; `RUN` lines exercise C/C++, with and without `SVE_OVERLOADED_FORMS`, under `+sve +sve2`; `REQUIRES: aarch64-registered-target`.
- Dependencies and lowering: depends on `<arm_sve.h>` and `FileCheck`; every function checks `svbool_t` narrowing via `llvm.aarch64.sve.convert.from.svbool.*`, then uses either `llvm.aarch64.sve.ldnt1.gather.scalar.offset.*`, `...gather.nxv*i8.p0`, or `...gather.uxtw.nxv4i8.p0`.
- Integration role: validates Clang builtin selection for signed-byte gather loads into 32-bit and 64-bit element result vectors, including overload naming and C++ mangling.
- Risks/study notes: all result paths use `sext` from `i8`, even when the C type is `svuint32_t`/`svuint64_t`; `u32offset` forms specifically test unsigned-extend addressing (`uxtw`), while scalar-base forms keep byte offsets unscaled.
