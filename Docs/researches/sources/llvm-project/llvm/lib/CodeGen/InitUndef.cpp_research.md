# Research: sources/llvm-project/llvm/lib/CodeGen/InitUndef.cpp

Source group: `group-006282-5df95cda3cf8`
Grouped report: `Docs/researches/groups/group-006282-5df95cda3cf8_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/InitUndef.cpp`
- Purpose: machine pass that inserts `INIT_UNDEF` pseudos to prevent register allocation from assigning undef inputs to overlapping early-clobber operands, and rewrites tied `NoRegister` passthrough operands back into `IMPLICIT_DEF`.
- Main symbols: `InitUndef::run`, `processBasicBlock`, `handleReg`, `handleSubReg`, `fixupIllOperand`, plus legacy/new-PM pass wrappers.
- Enablement/dependencies: runs only if `TargetSubtargetInfo::requiresDisjointEarlyClobberAndUndef()`; uses `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, and optional `DeadLaneDetector` when subregister liveness is enabled.
- Core logic: scans machine instructions with early-clobber defs; for virtual-register uses that are `undef` or trace back to an `IMPLICIT_DEF`, inserts `TargetOpcode::INIT_UNDEF` into the same block and rewrites the operand to use the new vreg.
- Subregister path: with lane tracking enabled, computes `UsedLanes & ~DefinedLanes`, gets covering subregister indexes, emits `INIT_UNDEF` for the needed subregs and stitches them into a full register via `INSERT_SUBREG`, then rewrites the original use.
- Tied-operand repair: if an instruction’s tied use operand is `MCRegister::NoRegister`, creates an `IMPLICIT_DEF` in the required regclass and rewires the tied operand before two-address processing.
- Integration role: this is a backend correctness workaround for allocator/constraint interactions, explicitly described as temporary until constraints are modeled better.
- Risks: comments note possible scheduling/register-pressure side effects and redundant copies for subregister cases; `DeadInsts` exists but is never populated in the visible code, so cleanup logic is currently inert.
