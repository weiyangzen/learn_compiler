# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCAsmInfo.cpp

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCAsmInfo.cpp`
- Purpose: configures generic assembly-format properties for AMDGPU targets and exposes target-specific max-instruction-length logic.
- Important symbols/config:
  - `atSpecifiers[]` maps AMDGPU relocation suffix syntax (`gotpcrel`, `rel32@lo`, `abs64`, etc.) to `AMDGPUMCExpr` specifiers.
  - Constructor sets ELF-style properties: pointer size by arch, upward-growing stack, instruction alignment/length, comment syntax `;`, inline asm markers, DWARF/CFI behavior, no integrated assembler.
  - `shouldOmitSectionDirective()` suppresses directives for certain HSA sections.
  - `getMaxInstLength()` refines max encoded instruction size by subtarget features (`NSAEncoding`, `GFX950/GFX1250`, `VOP3Literal`).
- Dependencies: `AMDGPUMCExpr`, `AMDGPUMCTargetDesc`, `MCAsmInfo`, target triple/subtarget info.
- Integration role: drives assembler/disassembler textual conventions and object emission assumptions.
- Risks:
  - `UseIntegratedAssembler = false` is a notable policy choice for toolchain behavior.
  - Max instruction length is feature-sensitive; mistakes affect parsing/streaming buffer assumptions.
- Study notes: tie `atSpecifiers` back to relocation handling in `AMDGPUELFObjectWriter.cpp`.
