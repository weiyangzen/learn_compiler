# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_zip1-fp64.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_zip1-fp64.c`
Purpose: validates q-suffixed `svzip1q` builtins under `+f64mm` for integer, FP, and `bfloat16` vectors. It checks mapping to `llvm.aarch64.sve.zip1q.*` intrinsics under both overloaded and explicit ACLE APIs.
Important symbols/config: `SVE_ACLE_FUNC`, `-fclang-abi-compat=latest`, and `+f64mm +sve`. Integration role is feature-specific zip interleave coverage. Risk: like the unzip q-tests, it locks spelling and overload resolution, not runtime behavior.
