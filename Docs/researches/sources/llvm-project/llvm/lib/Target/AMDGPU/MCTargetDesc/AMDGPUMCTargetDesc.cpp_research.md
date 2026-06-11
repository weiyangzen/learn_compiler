# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCTargetDesc.cpp

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCTargetDesc.cpp`
- Purpose: registers AMDGPU/R600 MC target components and implements small MC analysis helpers.
- Important symbols: creators for `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, `MCInstPrinter`, target streamers, and streamer/object backends; `AMDGPUMCInstrAnalysis::evaluateBranch` and `updateState`.
- Dependencies: generated instruction/register/subtarget tables, `TargetRegistry`, AMDGPU/R600 printers and streamers, feature bits such as `FeatureWavefrontSize32/64`, `FeatureAssemblerPermissiveWavesize`, and gfx12 VGPR-MSB instructions.
- Integration role: this is the MC registration entrypoint (`LLVMInitializeAMDGPUTargetMC`) that wires AMDGPU into LLVM’s asm/disasm/object pipeline.
- Risks/study notes: wave-size normalization is intentionally corrective and may toggle requested features; `evaluateBranch` assumes operand 0 is a 16-bit PC-relative immediate scaled by 4.
