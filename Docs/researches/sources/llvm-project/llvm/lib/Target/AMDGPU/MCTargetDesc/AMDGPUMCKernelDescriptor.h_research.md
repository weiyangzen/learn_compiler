# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCKernelDescriptor.h

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCKernelDescriptor.h`
- Purpose: declares the MC-layer representation of an AMDHSA kernel descriptor as a bundle of `const MCExpr *` fields.
- Important symbols: `MCKernelDescriptor` fields match key descriptor words (`group_segment_fixed_size`, `private_segment_fixed_size`, `compute_pgm_rsrc{1,2,3}`, `kernel_code_properties`, `kernarg_preload`); static helpers `getDefaultAmdhsaKernelDescriptor`, `bits_set`, `bits_get`.
- Dependencies: `llvm/Support/AMDHSAKernelDescriptor.h` for layout/bitfield constants; forward declarations keep this header light.
- Integration role: shared data contract between assembler/parser/resource accounting code and target streamers that render or serialize descriptors.
- Risks/study notes: no ownership or validation exists here; null/default field handling is left to callers and emitters.
