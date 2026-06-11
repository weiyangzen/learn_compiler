# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYRegisterInfo.cpp

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYRegisterInfo.cpp`
- Purpose: implements register masks, reserved registers, callee-save policy, and frame-index elimination.
- Important symbols/configuration: `getCallPreservedMask`, `getFrameRegister`, `getReservedRegs`, `getCalleeSavedRegs`, static helper `IsLegalOffset`, and `eliminateFrameIndex`.
- Dependencies: depends on `CSKYSubtarget` feature queries, frame-lowering queries, generated reginfo tables, and instruction helpers from `CSKYInstrInfo`.
- Integration role: central to stack/frame access legalization. `eliminateFrameIndex` also expands the carry-register pseudos `SPILL_CARRY` and `RESTORE_CARRY` into concrete loads/stores and bit tests before finishing FI elimination.
- Risks: offset legality is tied to `TSFlags & CSKYII::AddrModeMask`; if TableGen address modes change without updating `IsLegalOffset`, stack references can be mis-encoded. The carry spill/restore expansion has separate `E2` and pre-`E2` paths and is a likely source of backend-only bugs.
- Study notes: `eliminateFrameIndex` is the most important routine here. Follow its control flow in three phases: special pseudo expansion, frame-index reference computation, then large-offset scratch-register synthesis.
