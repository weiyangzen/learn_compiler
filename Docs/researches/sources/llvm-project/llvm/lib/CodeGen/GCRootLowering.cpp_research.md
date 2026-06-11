# Research: sources/llvm-project/llvm/lib/CodeGen/GCRootLowering.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GCRootLowering.cpp`
- Purpose: lowers legacy GC intrinsics (`gcread`, `gcwrite`, `gcroot`) and performs machine-level safe-point/root metadata collection.
- Important symbols/config: IR pass `LowerIntrinsics` calls `DoLowering()`; machine pass `GCMachineCodeAnalysis` inserts `GC_LABEL` after call safepoints and records stack offsets in `GCFunctionInfo`; `CouldBecomeSafePoint()` conservatively detects instructions before which roots must be initialized.
- Dependencies: `GCModuleInfo`/`GCFunctionAnalysis`, `MachineFrameInfo`, `TargetFrameLowering`, `TargetInstrInfo`, `IntrinsicInst`, and backend symbol creation through `MachineFunction` context.
- Integration role: two-stage GC pipeline: IR lowering replaces barriers with plain loads/stores and ensures roots are initialized; MIR analysis later records safepoints/frame offsets for the selected `GCStrategy`.
- Risks: only legacy `gcroot`-style infrastructure is handled here; root initialization is deliberately conservative and may add redundant null stores; machine safe-point discovery treats non-tail calls as safepoints.
- Study notes: read `DoLowering()` for IR rewriting, then `FindSafePoints()`/`FindStackOffsets()` for how backend metadata is attached to `GCFunctionInfo`.
