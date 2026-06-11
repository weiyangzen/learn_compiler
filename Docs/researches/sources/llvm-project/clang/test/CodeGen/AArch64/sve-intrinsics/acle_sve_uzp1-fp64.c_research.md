# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_uzp1-fp64.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_uzp1-fp64.c`
Purpose: validates q-suffixed `svuzp1q` ACLE builtins under `+f64mm`, including integer, FP, and `bfloat16` forms. It checks lowering to `llvm.aarch64.sve.uzp1q.*` intrinsics for both overloaded and non-overloaded spellings.
Important symbols/config: `SVE_ACLE_FUNC`, `-fclang-abi-compat=latest`, and `+f64mm +sve`; there is no `MODE_ATTR`/SME coverage in this file. Integration role is a feature-specific variant of unzip-half codegen. Risk/study note: this file is not testing semantics of element rearrangement, only that the correct q-form builtin reaches the right LLVM intrinsic.
