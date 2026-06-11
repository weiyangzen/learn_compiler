# Research: sources/llvm-project/llvm/lib/CodeGen/MachineFunction.cpp

Source group: `group-006290-4f74a99ddbba`
Grouped report: `Docs/researches/groups/group-006290-4f74a99ddbba_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineFunction.cpp`
- Purpose: core implementation of `MachineFunction`, plus embedded support for jump tables, constant pools, EH landing pads, call-site metadata, debug-instr references, MIR allocation/recycling, printing, and CFG viewing.
- Important symbols/configuration: hidden CLI `align-all-functions`; `MachineFunction::init`, `clear`, `RenumberBlocks`, `estimateFunctionSizeInBytes`, `assignBeginEndSections`; allocators for `MachineInstr`, `MachineBasicBlock`, `MachineMemOperand`; debug-instr-ref machinery `finalizeDebugInstrRefs`, `salvageCopySSA`; jump-table and constant-pool helpers; `needsFrameMoves`.
- Dependencies: broad integration with IR metadata/attributes, `TargetMachine`, `TargetSubtargetInfo`, frame lowering, register info, EH personalities, `LiveDebugValues`, `MCContext`, `MachineModuleInfo`.
- Integration role: this is the owning container and allocator for essentially all MIR state; nearly every CodeGen pass depends on its invariants.
- Risks: heavy manual lifetime management via bump allocators and recycler pools; many side tables must stay synchronized with MI mutation (`CallSitesInfo`, `CalledGlobalsInfo`, jump tables, debug substitutions). Visible bug risk: `MachineJumpTableInfo::ReplaceMBBInJumpTables` computes `MadeChange` but never updates it from `ReplaceMBBInJumpTable`, so it always returns `false`.
- Study notes: read in slices. `init` explains function-level policy setup; `clear` explains memory ownership; the debug-instr-ref path is the densest logic; jump-table/constant-pool code is self-contained utility code.
