# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_bfmmla.c

Source group: `group-005123-5a57d913b326`
Grouped report: `Docs/researches/groups/group-005123-5a57d913b326_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_bfmmla.c`
Purpose: Minimal CodeGen test for BF16 matrix multiply-accumulate, checking `svbfmmla_f32` lowers to `@llvm.aarch64.sve.fmmla.nxv4f32.nxv8bf16`.  
Important symbols/config: requires `+sve +bf16` and `-fclang-abi-compat=latest`; uses the standard overloaded/full-name macro but no SME `MODE_ATTR` helper in this file.  
Dependencies/integration: directly covers Clang’s mapping from ACLE `svbfmmla` to the specialized LLVM FMMLA intrinsic and the expected mixed vector types (`f32` accumulator, BF16 inputs).  
Risks/study notes: extremely narrow coverage, with just one function and no scalar/lane variants; good smoke test, not a comprehensive BF16 matrix-ops suite.
