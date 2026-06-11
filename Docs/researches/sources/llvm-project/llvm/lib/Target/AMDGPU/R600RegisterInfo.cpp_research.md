# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600RegisterInfo.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600RegisterInfo.cpp`
Purpose: target register info implementation for R600 register encoding, reserved registers, and a few target-specific queries. Important symbols: `getSubRegFromChannel`, `getReservedRegs`, `getHWRegChan`, `getHWRegIndex`, `getCFGStructurizerRegClass`, `isPhysRegLiveAcrossClauses`, and `reserveRegisterTuples`; it depends on generated register info, subtarget `InstrInfo`, and alias iteration. Integration/risk: reserves many special constants/PV/predicate/address registers and delegates indirect-register reservation to `InstrInfo`; `eliminateFrameIndex` is unimplemented because subroutines are unsupported, and `getCFGStructurizerRegClass` only handles `i32`.
