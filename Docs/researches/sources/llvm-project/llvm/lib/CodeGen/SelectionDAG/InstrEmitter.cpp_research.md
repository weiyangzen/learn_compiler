# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/InstrEmitter.cpp

Source group: `group-006304-5b57a127eb04`
Grouped report: `Docs/researches/groups/group-006304-5b57a127eb04_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/InstrEmitter.cpp`
Purpose: converts selected `SelectionDAG` nodes into concrete `MachineInstr`s, allocating virtual registers, constraining register classes, preserving machine/IR flags, and emitting debug/value-tracking instructions.

Important symbols/configuration:
- `CountResults` and `countOperands` define how SDNode results/operands map onto machine defs/uses, excluding chain/glue and handling physreg/register-mask implicit uses.
- `EmitMachineNode` is the main path for target-selected nodes; `EmitSpecialNode` handles target-independent leftovers like `CopyToReg`, `CopyFromReg`, labels, lifetime markers, pseudo probes, and inline asm.
- `EmitCopyFromReg`, `CreateVirtualRegisters`, `getVR`, `AddRegisterOperand`, `AddOperand`, `ConstrainForSubReg`: core register materialization and operand lowering machinery.
- Special subregister/value-composition handlers: `EmitSubregNode`, `EmitCopyToRegClassNode`, `EmitRegSequence`.
- Debug pipeline: `EmitDbgValue`, `EmitDbgInstrRef`, `EmitDbgNoLocation`, `EmitDbgValueList`, `EmitDbgValueFromSingleOp`, `EmitDbgLabel`, `AddDbgValueLocationOps`, `GetMOForConstDbgOp`.
- `MinRCSize = 4`: heuristic floor when trying to shrink a vreg into a tighter register class before falling back to emitting copies.

Dependencies:
- Depends on `SelectionDAGNodes`, `MachineInstrBuilder`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `TargetLowering`, `MachineConstantPool`, stackmap metadata, and DWARF debug metadata.
- Uses `MachineSDNode` memoperands and post-isel target hooks (`AdjustInstrPostInstrSelection`).
- Inline asm emission relies on `InlineAsm::Flag` encoding embedded in DAG operands.

Integration role:
- This is the bridge from already-selected DAG patterns to actual machine IR inserted into a `MachineBasicBlock`.
- It maintains `VRBaseMap`, the transient mapping from `SDValue` to base vreg/physreg, enabling later operands and debug nodes to reference emitted defs.
- It also propagates semantic flags from `SDNodeFlags` to `MachineInstr` flags and handles target op peculiarities like `STACKMAP`, `PATCHPOINT`, `STATEPOINT`, and convergence control glue.

Risks:
- Register-class reconciliation is subtle; when constraints conflict, the emitter may constrain or copy, affecting coalescing quality and correctness.
- Physreg defs/uses are inferred from multiple sources: implicit defs, extra SDNode results, glued users, `RegisterSDNode` operands. Missing one can mis-mark liveness/deadness.
- Debug instruction references intentionally allow partially unresolved vreg references for later fixup; consumers must finalize them correctly.
- Inline asm handling is operand-encoding-heavy and manually ties operands / early-clobbers, so it is a common source of backend-sensitive bugs.

Study notes:
- `EmitMachineNode` is the best entry point; it shows the full emission lifecycle.
- `AddOperand` is the type-dispatch center for SD operands: constants, frame indices, globals, block addresses, masks, symbols, or vregs.
- The debug code distinguishes “location by value now” from “location by instruction reference patched later”; that split matters for modern LLVM debug pipelines.
- Subregister handling is optimized for copy/coalescing opportunities, not just naïve emission.
