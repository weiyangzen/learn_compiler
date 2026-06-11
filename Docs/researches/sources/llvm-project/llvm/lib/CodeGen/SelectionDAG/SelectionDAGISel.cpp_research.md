# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp

Source group: `group-006311-050de08dfb0e`
Grouped report: `Docs/researches/groups/group-006311-050de08dfb0e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp`
- Purpose: core SelectionDAG instruction-selection implementation. It bridges LLVM IR lowering, optional `FastISel`, SelectionDAG legalization/combine/scheduling, and final `MachineInstr` emission for each `MachineFunction`.
- Important symbols/config:
  - CLI/debug knobs: `EnableFastISelAbort`, `EnableFastISelFallbackReport`, `UseMBPI`, many `view-*dags` and dump flags.
  - pass entrypoints: `SelectionDAGISelLegacy::runOnMachineFunction`, `SelectionDAGISelPass::run`, `SelectionDAGISel::runOnMachineFunction`.
  - per-function opt control: `OptLevelChanger`, `dontUseFastISelFor`, `maintainPGOProfile`.
  - pipeline stages: `SelectAllBasicBlocks`, `SelectBasicBlock`, `CodeGenAndEmitDAG`, `DoInstructionSelection`, `FinishBasicBlock`.
  - matcher/runtime support: `SelectCodeCommon`, `MorphNode`, `UpdateChains`, `HandleMergeInputChains`, `IsLegalToFold`, `EnforceNodeIdInvariant`.
- Dependencies and integration:
  - Pulls analyses from both legacy and new pass managers: AA, TLI/TTI, assumption cache, profile/BFI/BPI, stack protector, GC info, assignment tracking, libcall lowering, uniformity, machine module info.
  - Integrates tightly with `SelectionDAGBuilder`, `FunctionLoweringInfo`, `TargetLowering`, `TargetInstrInfo`, `ScheduleDAGSDNodes`, `FastISel`, and target-generated matcher tables.
  - Handles target hooks and ABI-sensitive lowering paths: custom inserters, post-isel hooks, EH personality setup, split CSR, stackmaps/patchpoints, inline asm operand selection.
- Key behavior:
  - Chooses between `FastISel` and DAG isel per block, with selective fallback around failed instructions or calls.
  - Runs DAG phases in fixed order: combine, type legalize, vector legalize, full legalize, post-legalize combine, select, schedule, emit, cleanup.
  - Performs substantial post-lowering fixups: register replacement via `RegFixups`, live-in copies, debug arg materialization, call/inline-asm detection, PHI repair after block splitting/switch lowering, stack protector expansion.
  - Interprets tblgen-generated matcher bytecode in `SelectCodeCommon`; this is the generic engine most targets rely on.
- Risks:
  - Highly stateful and mutation-heavy; correctness depends on subtle invariants like node IDs, chain/glue preservation, and restoring matcher state after DAG mutations.
  - Legacy/new PM analysis initialization is duplicated and can drift.
  - FastISel fallback logic interacts with debug info, tail calls, GC/statepoint handling, and split blocks; regressions tend to be nonlocal.
  - Many debug/EH/safepoint/stack-protector paths are target- and ABI-sensitive.
- Study notes:
  - Read in this order: `runOnMachineFunction` -> `SelectAllBasicBlocks` -> `SelectBasicBlock` -> `CodeGenAndEmitDAG` -> `DoInstructionSelection` -> `SelectCodeCommon`.
  - For matcher debugging, focus on `RecordedNodes`, `MatchScopes`, `InputChain/InputGlue`, and `ChainNodesMatched`.
  - For backend bugs around “Cannot select”, start at `SelectCodeCommon` and the target-generated matcher, not just target `Select()` overrides.
