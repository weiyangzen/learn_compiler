# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef3.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef3.c`
Purpose: validates `svundef3_*` lowering for `x3` SVE tuple types. The FileCheck expectations require a direct `ret { <vec>, <vec>, <vec> } undef` for each supported element kind.
Important symbols/config: `MODE_ATTR`, `<arm_sve.h>`, and wrappers over `svundef3_*`; both C and C++ names are checked, plus `+sve`/`+sme` compile-only runs with latest ABI mode. Integration role is tuple-width expansion coverage beyond `x2`. Risk/study note: this file is structurally repetitive; if one tuple-family builtin mapping changes, the whole family likely needs synchronized updates.
