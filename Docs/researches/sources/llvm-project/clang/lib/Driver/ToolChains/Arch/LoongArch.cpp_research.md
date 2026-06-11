# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/LoongArch.cpp

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/LoongArch.cpp`
Purpose: implements LoongArch ABI, CPU, and feature selection for driver/linker setup. Important symbols: `getLoongArchABI` (priority chain: `-m*-float` > `-mabi` > `-mfpu` > triple environment), `getLoongArchTargetFeatures`, `postProcessTargetCPUString`, and `getLoongArchTargetCPU`; dependencies include `Clang.h`/`CommonArgs` helpers, the LoongArch target parser, and host CPU detection for `native`. Integration role: converts high-level CLI choices into backend features such as `+lsx/+lasx/+relax/+f/+d` and enforces compatibility between SIMD and FPU width. Risks/study notes: several interactions are ordering-sensitive (`-msimd` before `-m[no-]lsx/-m[no-]lasx`); `-m*-float` can implicitly disable `lsx`; target-specific options are sometimes only “accepted but warned”; there is a duplicated `AddTargetFeature` call for strict-align, worth checking if intentional.
