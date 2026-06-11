# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNHazardRecognizer.cpp

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNHazardRecognizer.cpp`
- Implements the AMDGPU/GCN machine hazard recognizer used both as a scheduler query engine and as an instruction-fixup pass that inserts `S_NOP`, `V_NOP`, `S_WAITCNT*`, `S_MOV_B32`, `S_SETPRIO`, and similar workaround instructions.
- Key runtime/config knobs are hidden CLI options `amdgpu-mfma-padding-ratio`, `amdgpu-snop-padding`, and `amdgpu-wmma-vnop-hoisting`, plus statistics for WMMA hoisting success/failure.
- Core state is `EmittedInstrs`, `CurrCycleInstr`, subtarget/scheduler model references, optional `MachineLoopInfo`, and soft-clause tracking (`ClauseUses`/`ClauseDefs`). `MaxLookAhead` is AGPR-sensitive and controls hazard history depth.
- Main integration points are `getHazardType`, `PreEmitNoops`, `AdvanceCycle`, `ShouldPreferAnother`, and `fixHazards`. The file distinguishes “hazard recognizer mode” from passive scheduler inspection mode; some hazards only report, while others actively mutate MIR.
- Hazard coverage is broad: SMRD/VMEM/VALU/DPP/div-fmas/readlane-writelane/setreg/getreg/RFE/M0/inline-asm/NSA-to-VMEM/FP-atomic-to-denorm/MAI(MFMA/WMMA/XDL)/permlane/export-priority/LDS-direct/scratch-base forwarding. Many checks are subtarget-gated through `GCNSubtarget`.
- Cross-block analysis helpers `hasHazard` and `getWaitStatesSince` walk predecessor CFGs with customizable hazard/expiry/state-update callbacks, which is the backbone for non-local hazard detection.
- Several fixups are more than simple stalls: WMMA V_NOP hoisting to loop preheaders, `waitvdst` / `waitvsrc` operand rewriting on LDSDIR, bundled `S_GETPC_B64` offset repair, and synthetic register moves/swaps for the shift64 high-register bug.
- Risks/study notes: this is a dense matrix of hardware-specific rules with many hardcoded wait-state constants and schedule-latency assumptions. It is easy to break by changing opcode properties, named operands, or scheduler latencies. Inline asm is intentionally conservative. Bundle handling and “preserve history but cap lookahead” logic are subtle and worth tracing with `AdvanceCycle`/`processBundle`.
