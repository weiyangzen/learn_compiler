# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600FrameLowering.cpp

Source group: `group-006453-2bc8ebd31b92`
Grouped report: `Docs/researches/groups/group-006453-2bc8ebd31b92_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600FrameLowering.cpp`
- Purpose: computes frame-object references for R600’s register-backed private stack model.
- Key symbol: `R600FrameLowering::getFrameIndexReference`.
- Behavior:
  - Uses `R600RegisterInfo::getFrameRegister` as the frame base.
  - Starts stack allocation at `2 * (getStackWidth(MF) * 4)` bytes to avoid overwriting reserved work-group metadata.
  - Walks frame objects in index order, aligning each object and forcing at least 4-byte alignment so two objects never share one 32-bit register slot.
  - Returns a `StackOffset` in units of stack-width registers, not raw bytes.
- Dependencies: `MachineFrameInfo`, `R600Subtarget`, inherited `getStackWidth`.
- Integration role: feeds frame-index lowering and indirect-register reservation logic elsewhere in the backend.
- Risks: hardcoded 2-register reservation is marked `FIXME`; any mismatch with actual implicit data usage wastes or corrupts storage. Variable-sized objects are handled elsewhere by refusing indirect indexing.
- Study notes: compare with `R600TargetLowering::lowerFrameIndex` and `R600InstrInfo::getIndirectIndexEnd` to see how byte offsets become indirect register indices.
