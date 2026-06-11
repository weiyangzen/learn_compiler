# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUTargetStreamer.cpp

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUTargetStreamer.cpp`
- Purpose: implements asm and ELF target streamers for AMDGPU, including metadata emission, ELF flags, kernel descriptor rendering, LDS symbol handling, code-end padding, and `.amdgpu.info` serialization.
- Important symbols: `ForceGenericVersion` test knob; `getArchNameFromElfMach`/`getElfMach`; `AMDGPUTargetAsmStreamer` and `AMDGPUTargetELFStreamer` overrides; shared `forEachInfoScope` helper that canonicalizes per-function info emission.
- Dependencies: AMDGPU metadata verifier, target parser, ELF constants, PAL metadata support, `AMDGPUMCExpr` folding/printing, `MCKernelDescriptor`, `InfoSectionData`, and `MCELFStreamer`.
- Integration role: converts MC-layer AMDGPU state into human-readable directives or ELF sections/notes/header flags. It is the main ABI-facing serialization logic in this subset.
- Risks/study notes: large architecture/version switch tables are easy to drift; `EmitAmdhsaKernelDescriptor` is highly feature- and code-object-version-sensitive; ELF emission contains a FIXME around `R_AMDGPU_REL64` vs `ABS64`; string table offsets for `.amdgpu.info` use `UINT32_MAX` as “empty” sentinel.
