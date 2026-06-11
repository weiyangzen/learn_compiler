# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/RegBankSelect.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/RegBankSelect.h`
- Purpose: declares the GlobalISel register-bank selection `MachineFunctionPass` that assigns generic virtual registers to target register banks, either `Fast` or `Greedy`, based on target-provided `RegisterBankInfo` mappings and repair costs.
- Important symbols: `RegBankSelect`, nested insertion-point model (`InsertPoint`, `InstrInsertPoint`, `MBBInsertPoint`, `EdgeInsertPoint`), repair planner `RepairingPlacement`, and cost model `MappingCost`. Public pass properties require `IsSSA` and `Legalized`, set `RegBankSelected`, and clear `NoPHIs`.
- Dependencies: tightly coupled to `MachineIRBuilder`, `MachineRegisterInfo`, `TargetRegisterInfo`, `RegisterBankInfo`, `MachineBlockFrequencyInfo`, `MachineBranchProbabilityInfo`, and optimization remarks. Repair logic explicitly reasons about CFG splitting and block/edge frequencies.
- Integration role: this is a core GlobalISel mid-pipeline interface between legalization and later target-specific constrainting/selection; targets must supply `RegisterBankInfo::getInstrMapping`.
- Risks/invariants: materialization APIs assert heavily (`canMaterialize`, split-state invariants, insertion before PHIs / after terminators). Costing mixes local and non-local costs and can saturate; misuse around PHIs, edge splitting, or physical-register aliasing could silently skew mapping quality.
- Study notes: focus on `computeMapping`, `findBestMapping`, `tryAvoidingSplit`, and `applyMapping` as the decision pipeline; the header comment gives the intended greedy cost formula and repair-copy semantics.
