# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64StorePairSuppress.cpp

Source group: `group-006420-0d068497feda`
Grouped report: `Docs/researches/groups/group-006420-0d068497feda_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64StorePairSuppress.cpp`
Purpose: machine pass that marks some floating-point stores as ineligible for store-pair formation when pairing would worsen scheduling/resource pressure.

Important symbols/configuration:
- `shouldAddSTPToBlock()` compares resource length before/after replacing two `STRDui` with one `STPDi` using `MachineTraceMetrics` and the target scheduling model.
- `isNarrowFPStore()` matches narrow FP store opcodes (`STRSui`, `STRDui`, `STURSi`, `STURDi`).
- `runOnMachineFunction()` scans blocks for consecutive same-base narrow FP stores and calls `TII->suppressLdStPair(MI)` when pairing should be suppressed.

Dependencies/integration:
- Depends on `MachineTraceMetricsWrapperPass`, `AArch64InstrInfo`, `AArch64Subtarget`, `TargetSchedModel`.
- Runs as a machine optimization pass in the AArch64 ILP stage before the main load/store pair optimizer.

Risks:
- Heuristic only considers consecutive same-base narrow FP stores within one block; it is not a complete pairing analysis.
- If scheduling classes are variant/invalid, the pass silently falls back to allowing pairing.
- The function returns `false` even though it mutates internal `MachineMemOperand` flags; that is intentional here but easy to misread during debugging.

Study notes:
- This is a profitability guard pass, not the pairing pass itself.
- The key idea is resource-height sensitivity: STP helps in load/store-limited blocks but can hurt in FP-limited blocks.
