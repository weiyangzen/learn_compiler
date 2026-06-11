# Research: sources/llvm-project/llvm/lib/CodeGen/EHContGuardTargets.cpp

Source group: `group-006276-61dee189d845`
Grouped report: `Docs/researches/groups/group-006276-61dee189d845_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/EHContGuardTargets.cpp`
- Purpose: machine-function pass that records valid Windows EH continuation targets by attaching/collecting symbols from EH continuation target blocks.
- Important symbols: `EHContGuardTargets::runOnMachineFunction`, statistic `EHContGuardTargetsFound`, and factory `createEHContGuardTargetsPass`.
- Dependencies: `MachineFunction`, `MachineBasicBlock`, `MachineModuleInfo`/pass registration, and module flag lookup via `getModuleFlag("ehcontguard")`.
- Integration role: this is a small enabling pass for `/guard:ehcont`; it only runs meaningfully when the module flag is set and the function reports EH continuation targets, then pushes each target symbol into `MachineFunction` metadata for later table emission.
- Risks: behavior is entirely gated by preexisting `MBB.isEHContTarget()`/`MBB.getEHContSymbol()` annotations and `MF.hasEHContTarget()`. If earlier phases fail to mark targets, this pass becomes a no-op.
- Study notes: despite the comments mentioning `catchret`, the implementation is broader in terms of “EH continuation targets”; the real output is symbol collection, not code mutation.
