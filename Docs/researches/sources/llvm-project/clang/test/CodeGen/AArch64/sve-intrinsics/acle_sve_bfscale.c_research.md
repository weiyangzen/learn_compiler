# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_bfscale.c

Source group: `group-005123-5a57d913b326`
Grouped report: `Docs/researches/groups/group-005123-5a57d913b326_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_bfscale.c`
Purpose: Tests BF16 floating-point scale intrinsics `svscale_*` against `@llvm.aarch64.sve.fscale.nxv8bf16`, including predication policies and scalar exponent forms.  
Important symbols/config: requires `+sve-bfscale`; `RUN` lines also validate acceptance under `+sme +sme2 +sve-bfscale`; `MODE_ATTR` enables streaming-mode declarations; `_n_bf16_*` functions check scalar `int16_t` broadcast into `<vscale x 8 x i16>`.  
Dependencies/integration: relies on BF16 vector support, SVE predicate conversion from `svbool_t`, and the newer BFScale target feature being wired through Clang and LLVM IR.  
Risks/study notes: only BF16 is covered in the visible file, so feature enablement is exercised more than cross-type semantics; useful for spotting target-feature gating regressions and predicated floating-point scale lowering.
