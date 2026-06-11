# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/RegBankSelect.cpp

Source group: `group-006281-4d1f3749a75b`
Grouped report: `Docs/researches/groups/group-006281-4d1f3749a75b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/RegBankSelect.cpp`
- Purpose: assigns register banks to generic virtual registers, either with a default fast mapping or a costed greedy search that may insert repair code.
- Important symbols: `RegBankSelectMode`, `ImpossibleRepairCost`, `assignmentMatch`, `repairReg`, `getRepairCost`, `findBestMapping`, `computeMapping`, `applyMapping`, `assignInstr`, `assignRegisterBanks`, `checkFunctionIsLegal`, and nested `RepairingPlacement` / `InsertPoint` / `MappingCost`.
- Dependencies: `RegisterBankInfo`, `TargetRegisterInfo`, `MachineBlockFrequencyInfo`, `MachineBranchProbabilityInfo`, `LegalizerInfo`, `Utils`, `MachineOptimizationRemarkEmitter`.
- Integration role: this is the main GlobalISel regbank-assignment pass between legalization and target instruction selection; it also performs legality checking in debug builds before mapping.
- Risks: several repair paths are incomplete or fatal (`multiple insertion points`, split-between-terminators, irregular breakdown repair); the greedy cost model is approximate and overflow-aware rather than exact; edge-splitting logic is constrained by legacy MIR terminator representation assumptions.
- Study notes: the core workflow is “enumerate target mappings -> compute operand repair placements/cost -> apply chosen mapping via `RegisterBankInfo::applyMapping`”; `RepairingPlacement` is where most control-flow-sensitive complexity lives.
