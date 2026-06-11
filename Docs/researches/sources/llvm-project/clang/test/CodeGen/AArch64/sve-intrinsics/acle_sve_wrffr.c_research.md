# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_wrffr.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_wrffr.c`
Purpose: minimal test for `svwrffr`, checking that the ACLE wrapper lowers to a single `llvm.aarch64.sve.wrffr` call. It also checks C++ mangling and plain `+sve` compile success.
Important symbols/config: only `<arm_sve.h>` and a single `svbool_t` parameter are involved; no overloaded-name or SME-path machinery. Integration role is smoke coverage for the FFR write builtin. Risk is low, but the test is intentionally narrow and would miss calling-convention regressions beyond intrinsic emission.
