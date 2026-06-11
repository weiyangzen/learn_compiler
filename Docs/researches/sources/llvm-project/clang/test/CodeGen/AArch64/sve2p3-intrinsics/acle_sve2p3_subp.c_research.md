# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_subp.c

Source group: `group-005162-bafc4708abf9`
Grouped report: `Docs/researches/groups/group-005162-bafc4708abf9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_subp.c`
Purpose: tests predicated pairwise subtract intrinsics `svsubp` across element widths and policy variants `_m`, `_x`, and `_z`. It covers both signed and unsigned data types.

Important symbols/configuration: `SVE_ACLE_FUNC(A1,A2,A3)` builds names like `svsubp_s16_z`; `ATTR` handles SME/SVE streaming attributes. Checks show three distinct lowering patterns: direct passthrough for `_m`/`_x`, explicit zeroing of inactive lanes for `_z`, and `@llvm.aarch64.sve.convert.from.svbool.*` when element widths narrower than `svbool_t` require predicate conversion.

Dependencies/integration: depends on `<arm_sve.h>`, scalable predicate conversion intrinsics, and FileCheck against non-optimized IR. This is a good reference for how Clang materializes predication policies before calling a shared LLVM intrinsic `llvm.aarch64.sve.subp.nxv*`.

Risks/study notes: `_m` and `_x` end up looking identical at this IR level for these wrappers, so semantic differences may be enforced later or by surrounding convention rather than different intrinsic IDs. Predicate-width conversion is a recurring SVE frontend pattern worth recognizing.
