# Research: sources/llvm-project/llvm/include/llvm/MC/MCCodeEmitter.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCCodeEmitter.h`
Purpose: abstract instruction encoder interface from `MCInst` to bytes plus fixups. Important symbols: `MCCodeEmitter`, pure virtual `encodeInstruction`, and protected fatal helpers for unsupported instructions/operands. Dependencies: `MCInst`, `MCFixup`, `MCSubtargetInfo`, small-vector byte/fixup buffers. Integration role: target code emitter plugs into `MCAssembler`/`MCObjectStreamer` to produce encoded fragments. Risks/study notes: emitters must split immediate encoding between raw bytes and generated fixups correctly; unsupported-reporting helpers are intended for generated encoders.
