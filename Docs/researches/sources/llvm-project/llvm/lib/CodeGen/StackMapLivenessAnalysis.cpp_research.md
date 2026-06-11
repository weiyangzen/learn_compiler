# Research: sources/llvm-project/llvm/lib/CodeGen/StackMapLivenessAnalysis.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/StackMapLivenessAnalysis.cpp`
Purpose: computes physical register live-out sets at `PATCHPOINT` instructions and materializes them as reg-live-out operands for stackmap consumers.

Important symbols/configuration:
- Hidden flag `-enable-patchpoint-liveness` can disable the pass.
- Requires `MachineFunctionProperties().setNoVRegs()`, so it runs after virtuals are gone.
- `calculateLiveness()` walks each MBB backward using `LivePhysRegs`.
- `addLiveOutSetToMI()` appends a `MachineOperand::CreateRegLiveOut`.
- `createRegisterMask()` allocates the mask from `MachineFunction` and lets the target tweak it via `TRI->adjustStackMapLiveOutMask()`.

Dependencies:
- `LivePhysRegs`, `MachineFrameInfo::hasPatchPoint()`, `TargetRegisterInfo`.
- Legacy machine pass infrastructure and LLVM statistics.

Integration role:
- Feeds later stackmap serialization by attaching live-out masks directly to patchpoint MIs.
- Preserves CFG and other analyses; only mutates patchpoint instructions when present.

Risks:
- Only handles `TargetOpcode::PATCHPOINT`, not generic stackmap/statepoint opcodes here.
- Assumes backward physreg liveness is sufficient at MBB granularity; no extra dataflow across blocks beyond `addLiveOuts(MBB)`.
- If target mask adjustment is wrong, runtime stackmap consumers get bad live-out metadata.

Study notes:
- This is the bridge between generic machine liveness and the `StackMaps` encoder.
- The statistics counters show intended debugging/coverage usage.
