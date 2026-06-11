# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCKernelDescriptor.cpp

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCKernelDescriptor.cpp`
- Purpose: builds default HSA kernel descriptor MC expressions and provides bitfield set/get helpers over `MCExpr` trees rather than concrete integers.
- Important symbols: `MCKernelDescriptor::getDefaultAmdhsaKernelDescriptor`, `bits_set`, `bits_get`. Defaults are assembled from `MCConstantExpr`, `MCBinaryExpr`, and `MCUnaryExpr`.
- Dependencies: ISA version parsing (`getIsaVersion`), subtarget feature bits (`FeatureDX10ClampAndIEEEMode`, `FeatureWavefrontSize32`, `FeatureCuMode`, `FeatureTgSplit`), and `amdhsa::*` bitfield constants from `AMDHSAKernelDescriptor.h`.
- Integration role: supplies the base descriptor state later printed as `.amdhsa_*` directives or emitted into ELF kernel descriptor objects.
- Risks/study notes: all fields remain symbolic `MCExpr`s, so downstream folding quality matters; feature-gated defaults are architecture-sensitive, especially gfx10+ WGP/wave32 bits and gfx90a TG split.
