# Research: sources/llvm-project/llvm/lib/Target/DirectX/DirectXRegisterInfo.h

Source group: `group-006500-519a0f17120d`
Grouped report: `Docs/researches/groups/group-006500-519a0f17120d_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DirectXRegisterInfo.h`
Purpose: declares stub register-info class. Important symbols: `DirectXRegisterInfo` inheriting `DirectXGenRegisterInfo`, overrides for callee-saved/reserved/frame-index/frame-register queries. Dependencies: generated register tables, `TargetRegisterInfo`. Integration role: paired with `DirectXInstrInfo` and subtarget. Risks/study notes: constructor hardcodes `DirectXGenRegisterInfo(0)`, so register zero/root assumptions come from generated data.
