# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_pnext.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_pnext.c`
- Purpose: verifies `svpnext_b8/b16/b32/b64`, which advance to the next active predicate bit pattern for different logical element sizes.
- Important symbols/config: only `MODE_ATTR` is defined here; functions call the concrete ACLE names directly rather than via `SVE_ACLE_FUNC`.
- Dependencies/integration: `b16/b32/b64` forms convert `svbool_t` to narrower predicate vectors before calling `llvm.aarch64.sve.pnext.*`, then convert back with `convert.to.svbool.*`; `b8` stays in the full predicate shape.
- Risks/study notes: this file is a clean example of the “predicate-as-logical-lane-width” convention in Clang SVE lowering; bugs here often come from mismatched predicate packing/unpacking rather than the core intrinsic.
