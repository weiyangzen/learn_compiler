# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600FrameLowering.h

Source group: `group-006453-2bc8ebd31b92`
Grouped report: `Docs/researches/groups/group-006453-2bc8ebd31b92_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600FrameLowering.h`
- Purpose: declares the R600-specific frame lowering subclass.
- Key symbols: `R600FrameLowering`, overridden `getFrameIndexReference`, empty `emitPrologue`/`emitEpilogue`, `hasFPImpl` returning `false`.
- Configuration: inherits `AMDGPUFrameLowering` constructor parameters directly; no dedicated frame pointer or emitted prologue/epilogue code in this model.
- Integration role: formalizes that R600 stack objects are compile-time mapped into registers/private memory rather than managed with normal CPU-like stack adjustment.
- Risks: empty prologue/epilogue is correct only if every caller honors the register/private-stack abstraction.
- Study notes: this header is small, but it defines the constraints the rest of the lowering code assumes: no FP, no runtime stack adjustment, frame references are synthetic.
