# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUPALMetadata.h

Source group: `group-006465-da5d1a993a45`
Grouped report: `Docs/researches/groups/group-006465-da5d1a993a45_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUPALMetadata.h`
Purpose: declaration of the PAL metadata builder/serializer used by AMDGPU asm and ELF streamers.

- The class owns both format state (`BlobType`) and the mutable MsgPack document/cached subnodes (`Registers`, `HwStages`, `ShaderFunctions`, `ComputeRegisters`, `GraphicsRegisters`), plus delayed-expression state (`DelayedExprs`, `REM`, `ResolvedAll`).
- Public setters cover stage registers, resource counts, scratch sizes, entry points, function-level metadata, wave32 enablement, and direct compute/graphics register updates.
- Output surfaces are `toString` for asm directives and `toBlob` for note payload emission; input surfaces are `readFromIR`, `setFromBlob`, and `setFromString`.
- `RegisterExprMap` tracks symbolic register writes by register number so repeated `setRegister(..., MCExpr*)` calls can be OR-composed rather than overwritten.
- Version-query helpers (`getPALMajorVersion`, `getPALMinorVersion`, `getPALVersion`) and `resolvedAllMCExpr()` expose state needed by higher emitters.
- Integration role: this header defines the metadata mutation API consumed by AMDGPU printer/streamer code; it also formalizes the split between legacy PAL metadata and new AMDGPU metadata note formats.
- Risks: the class is stateful and caches document subnodes, so `reset()` is required for safe reuse. Many operations create nodes on demand, which is convenient but can hide accidental schema growth.
- Study notes: pair this header with `AMDGPUDelayedMCExpr.h` and the `.cpp` schema helper methods. The private `ref*`/`get*` methods reveal the intended tree shape of the MsgPack document.
