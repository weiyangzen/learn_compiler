# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_neon_fp8_fmla.c

Source group: `group-005104-7b850f459fcf`
Grouped report: `Docs/researches/groups/group-005104-7b850f459fcf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_neon_fp8_fmla.c`
- Purpose: exercises FP8 fused multiply-accumulate ACLE intrinsics for F16 (`fmlalb`/`fmlalt`) and F32 (`fmlallbb/bt/tb/tt`) plus lane/laneq forms.
- Important symbols/configuration: source wrappers cover bottom/top half selection and all visible lane-indexed forms; every path checks `llvm.aarch64.set.fpmr` before `llvm.aarch64.neon.fp8.*` calls.
- Dependencies: `arm_neon.h`, `+neon +bf16 +fp8 +fp8fma`; mem2reg+sroa; C/C++ runs.
- Integration role: regression surface for ACLE name parsing, lane immediate propagation, accumulator ABI, and mapping to backend intrinsics like `fmlalb`, `fmlalt`, `fmlallbb`, etc.
- Risks/study notes: naming encodes operand-half selection; study this file with the backend intrinsic suffixes side by side, since errors here are usually silent mis-selection rather than type mismatches.
