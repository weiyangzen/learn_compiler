# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_recps.c

Source group: `group-005139-2bd86e1c3b78`
Grouped report: `Docs/researches/groups/group-005139-2bd86e1c3b78_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_recps.c`
- Purpose: Tests reciprocal-step builtins `svrecps_f16/f32/f64`, each taking two vector operands.
- Important symbols/configuration: Uses `-fclang-abi-compat=latest` plus the shared `MODE_ATTR`/`SVE_ACLE_FUNC` setup; coverage spans C/C++ and overloaded/non-overloaded forms.
- Dependencies/integration role: Checks direct lowering to `llvm.aarch64.sve.frecps.x.nxv8f16/nxv4f32/nxv2f64`, making this the two-input floating-point counterpart to `acle_sve_recpe.c`.
- Risks/study notes: There is no predication or scalar broadcast here, so failures would most likely indicate frontend builtin mapping, signature, or ABI drift rather than complex lowering logic.
