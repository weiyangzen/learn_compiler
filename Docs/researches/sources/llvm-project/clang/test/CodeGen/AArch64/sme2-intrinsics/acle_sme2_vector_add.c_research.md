# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_vector_add.c

Source group: `group-005119-10c5050d2673`
Grouped report: `Docs/researches/groups/group-005119-10c5050d2673_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_vector_add.c`
Purpose: checks tuple-vector add operations where a multi-vector tuple is added to a single vector of the same element width.

Important symbols/config:
- Requires `+sme +sme2 +sme-i16i64 +sme-f64f64` and latest ABI compatibility mode.
- `SVE_ACLE_FUNC` supports overloaded forms.
- Visible coverage is “Multi-Single Vector” only, for tuple widths `x2` and `x4`.
- Element families covered here are integer types `s/u8/16/32/64`.
- IR lowering uses `@llvm.aarch64.sve.add.single.x{2,4}.*`.

Dependencies/integration role:
- Ensures tuple ABI coercion plus scalar-vector broadcast semantics are preserved in LLVM intrinsic selection.
- Provides regression coverage for the newer tuple add surface.

Risks/study notes:
- This file does not show tuple+tuple add or floating variants; scope is intentionally narrow.
- If failures appear, compare tuple arity and element width first, since the IR intrinsic naming encodes both.
