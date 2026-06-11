# Research: sources/llvm-project/llvm/lib/Target/DirectX/DirectXSubtarget.h

Source group: `group-006500-519a0f17120d`
Grouped report: `Docs/researches/groups/group-006500-519a0f17120d_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DirectXSubtarget.h`
Purpose: declares the DirectX subtarget wrapper. Important symbols: members `InstrInfo`, `FL`, `TL`; accessors `getTargetLowering()`, `getFrameLowering()`, `getInstrInfo()`, `getRegisterInfo()`, and generated `ParseSubtargetFeatures()`. Dependencies: frame/instr/target-lowering headers, generated subtarget info. Integration role: glue object handed to codegen and TTI. Risks/study notes: no explicit subtarget state fields are present beyond composed helper objects.
