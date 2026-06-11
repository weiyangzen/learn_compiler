# Research: sources/llvm-project/llvm/lib/CodeGen/MachineFunctionPass.cpp

Source group: `group-006290-4f74a99ddbba`
Grouped report: `Docs/researches/groups/group-006290-4f74a99ddbba_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineFunctionPass.cpp`
- Purpose: shared `MachineFunctionPass` driver logic for legacy PM machine passes, including property checks, size-change remarks, dropped-variable stats, and `--print-changed` support.
- Important symbols/configuration: hidden CLI `dropped-variable-stats-mir`; `runOnFunction`; preserved-analysis list in `getAnalysisUsage`; machine-function property enforcement via `RequiredProperties`, `ClearedProperties`, `SetProperties`.
- Dependencies: `MachineModuleInfo`, many preserved IR analyses, optimization remark emitters, dropped-variable stats tooling, print/diff infrastructure.
- Integration role: standard entrypoint used by legacy MIR passes to fetch/create `MachineFunction`, enforce invariants, run pass logic, and maintain pass-manager bookkeeping.
- Risks: property misuse surfaces as debug-only failures; changed-printing serializes whole MIR and can be expensive; size remarks depend on instruction counts only, not semantic/code-size reality.
- Study notes: the most useful part is the contract around machine-function properties and the unusual fact that MIR passes explicitly preserve many IR analyses because LLVM IR CFG is separate from MachineBasicBlock CFG.
