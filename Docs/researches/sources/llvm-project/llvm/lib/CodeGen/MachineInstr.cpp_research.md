# Research: sources/llvm-project/llvm/lib/CodeGen/MachineInstr.cpp

Source group: `group-006291-0e17ddb93ea9`
Grouped report: `Docs/researches/groups/group-006291-0e17ddb93ea9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineInstr.cpp`
- Purpose: core `MachineInstr` implementation. This file owns operand storage/lifetime, use-def list maintenance, memoperand/symbol side data, equality/comparison logic, debug-value helpers, printing/dumping, alias queries, and many small legality/profitability predicates used by other CodeGen passes.
- Important symbols/configuration: `PrintMIAddrs`; constructors and `addImplicitDefUseOperands`; operand mutation (`addOperand`, `removeOperand`, `insert`, `tieOperands`, `findTiedOperandIdx`); extra-info packing via `setExtraInfo`; IR flag import via `copyFlagsFromInstruction`; motion/deadness helpers (`isSafeToMove`, `wouldBeTriviallyDead`, `isDead`); memory queries (`mayAlias`, `hasOrderedMemoryRef`, `isDereferenceableInvariantLoad`); printing path (`print`, `dump`, `dumpr`); spill/debug builders like `buildDbgValueForSpill`.
- Dependencies: heavily coupled to `MachineFunction`, `MachineBasicBlock`, `MachineRegisterInfo`, `MachineMemOperand`, `MCInstrDesc`, `TargetInstrInfo`, `TargetRegisterInfo`, `AliasAnalysis`, debug metadata (`DIExpression`, `DILocalVariable`, `DILabel`), and stackmap/statepoint helpers.
- Integration role: this is the substrate used by nearly every machine-level transform. Passes like LICM, bundling, cleanup, register allocation, and debug-info maintenance rely on these predicates and mutation routines being correct.
- Risks: many routines assume a valid parent/function context; tied-operand bookkeeping is fragile across insert/remove; memoperand cloning/merging is intentionally conservative; physical-register semantics differ sharply from virtual registers; `isSafeToMove` and alias checks are conservative and easy to misuse if a pass assumes stronger guarantees.
- Study notes: follow three clusters first: operand storage/use-lists, memory side-data (`MachineMemOperand`/symbols), and move/deadness legality. Then read printing/debug helpers for how MIR is surfaced and how debug instructions differ from normal defs/uses.
