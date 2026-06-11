# Research: sources/llvm-project/llvm/lib/CodeGen/TwoAddressInstructionPass.cpp

Source group: `group-006316-a413a64d32b6`
Grouped report: `Docs/researches/groups/group-006316-a413a64d32b6_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TwoAddressInstructionPass.cpp`
- Purpose: lowers tied/two-address `MachineInstr`s from SSA-style `A = B op C` into copy-plus-inplace form, while trying to reduce the extra copy cost via commuting, 3-address conversion, load unfolding, statepoint special-casing, and limited rescheduling.
- Key symbols/config: `TwoAddressInstructionImpl`, legacy/new PM wrappers, stats like `NumCommuted`/`NumConvertedTo3Addr`, and hidden CLI knobs `twoaddr-reschedule`, `twoaddr-analyze-revcopy-tied`, `dataflow-edge-limit`.
- Important mechanics: tracks per-block instruction order in `DistanceMap`; builds `SrcRegMap`/`DstRegMap` from copy chains to predict profitable coalescing; handles tied operands with `collectTiedOperands`, `processTiedPairs`, `processStatepoint`; rewrites `INSERT_SUBREG` to `COPY`; expands `REG_SEQUENCE` during de-SSA.
- Dependencies/integration: tightly coupled to `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, and optional `LiveVariables` / `LiveIntervals` / `SlotIndexes`; preserves or updates those analyses when available, so it sits in the pre-regalloc machine pipeline where non-SSA virtuals are acceptable.
- Risks/study notes: correctness depends on careful kill/dead/subrange maintenance; many transforms are heuristic and block-local; behavior differs materially depending on whether `LIS`/`LV` are present; study `tryInstructionTransform`, `processTiedPairs`, and `eliminateRegSequence` first because they contain most semantic rewriting.
