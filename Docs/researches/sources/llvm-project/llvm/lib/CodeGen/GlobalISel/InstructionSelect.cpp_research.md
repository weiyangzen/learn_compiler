# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/InstructionSelect.cpp

Source group: `group-006280-3e3c43247911`
Grouped report: `Docs/researches/groups/group-006280-3e3c43247911_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/InstructionSelect.cpp`
- Purpose: pass wrapper that converts legalized generic MIR into target instructions by driving the target `InstructionSelector` over the whole `MachineFunction`.
- Important symbols/config:
  - `InstructionSelect` is a `MachineFunctionPass`; depends on `TargetPassConfig`, `GISelValueTrackingAnalysisLegacy`, and opt-only profile/BFI analyses.
  - `GlobalISelCounter` debug counter can force fallback after selection.
  - `MIIteratorMaintainer` tracks insertions/erasures during reverse iteration so selectors may delete neighboring instructions safely.
- Dependencies/integration:
  - Requires a target-provided `InstructionSelector`, `TargetLowering::finalizeLowering`, and legal MIR input.
  - Consumes value-tracking/profile info and emits GISel failure remarks via `MachineOptimizationRemarkEmitter`.
  - Runs after legalizer/regbank phases and before later target-specific machine passes.
- Behavior highlights:
  - Skips functions already marked `FailedISel`.
  - Traverses machine blocks in postorder and instructions in reverse order; each `selectInstr` can delete dead code, remove pre-isel hints / `G_CONSTANT_FOLD_BARRIER`, erase `G_INVOKE_REGION_START`, or delegate to target selector.
  - After selection, prunes unreachable block contents, removes redundant same-regclass `COPY`s, validates all vregs have classes/sane sizes in debug builds, discovers `hasCalls`/`hasInlineAsm`, finalizes lowering, emits rule coverage, and clears virtual-register LLTs.
- Risks:
  - Block count is asserted stable in debug builds; selectors inserting blocks are treated as unsupported.
  - Selection failure or missing regclass/size mismatches are fatal to the pass.
  - Reverse-iteration correctness relies on observer bookkeeping; target selectors that mutate aggressively must respect it.
- Study notes:
  - `selectMachineFunction` shows the pass contract; `selectInstr` shows the few generic cleanups performed before target selection.
