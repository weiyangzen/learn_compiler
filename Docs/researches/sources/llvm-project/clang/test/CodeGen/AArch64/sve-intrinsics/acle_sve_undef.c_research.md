# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef.c`
Purpose: codegen test for scalar SVE `svundef_*` ACLE builtins across signed/unsigned integer, FP, `mfloat8`, and `bfloat16` vector types. It checks that each wrapper returns raw LLVM `undef` of the expected scalable vector type in both C and C++, and also compiles under `+sve` and `+sme`.
Important symbols/config: `MODE_ATTR` conditionally adds `__arm_streaming` under SME; each `test_svundef_*` is a one-line wrapper around `<arm_sve.h>` builtins. Integration role is to pin Clang header/builtin lowering and ABI surface for “undefined vector value” constructors. Main risk is semantic fragility around LLVM `undef`/poison evolution: these tests intentionally assert exact IR spelling.
