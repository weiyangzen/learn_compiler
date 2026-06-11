# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_matmul_fp64.c

Source group: `group-005133-7ba6d8dbb841`
Grouped report: `Docs/researches/groups/group-005133-7ba6d8dbb841_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_matmul_fp64.c`
- Purpose: FP64 counterpart to the FP32 matrix-multiply test, covering `svmmla_f64`.
- Important symbols/configuration: Requires `+f64mm` plus `+sve`; same overloaded/non-overloaded macro strategy; single function `test_svmmla_f64`.
- Dependencies: `<arm_sve.h>`; LLVM intrinsic `llvm.aarch64.sve.fmmla.nxv2f64.nxv2f64`; `FileCheck`.
- Integration role: Confirms the dedicated FP64 matrix multiply ACLE entry point lowers directly to the expected scalable-vector `fmmla` intrinsic and that C++ mangling stays stable.
- Risks: Like the FP32 file, coverage is intentionally minimal and only exercises the happy path with feature enabled.
- Study notes: The main difference from the FP32 version is scalable lane shape: FP64 uses `<vscale x 2 x double>` instead of `<vscale x 4 x float>`, which is a concise illustration of how SVE element width changes scalable vector arity.
