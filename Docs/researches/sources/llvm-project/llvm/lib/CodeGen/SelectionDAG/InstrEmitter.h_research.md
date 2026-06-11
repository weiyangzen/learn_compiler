# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/InstrEmitter.h

Source group: `group-006304-5b57a127eb04`
Grouped report: `Docs/researches/groups/group-006304-5b57a127eb04_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/InstrEmitter.h`
Purpose: declaration surface for `InstrEmitter`, the SelectionDAG-to-MachineInstr emission helper.

Important symbols/configuration:
- `VRBaseMapType = SmallDenseMap<SDValue, Register, 16>`: per-emission mapping from DAG values to emitted registers.
- State members capture the current machine context: `MF`, `MRI`, `TII`, `TRI`, `TLI`, current `MBB`, insertion point, and `EmitDebugInstrRefs`.
- Public API is small and task-focused: `CountResults`, debug-emission methods, `EmitNode`, `getBlock`, `getInsertPos`, constructor.
- Private helpers expose the internal split between machine-node emission, special-node emission, operand emission, vreg allocation, and subregister handling.

Dependencies:
- Includes `DenseMap`, `MachineBasicBlock`, and `SelectionDAGNodes`; forward-declares `MachineInstrBuilder`, `MCInstrDesc`, debug node classes, `TargetLowering`, and `TargetMachine`.

Integration role:
- Provides the interface consumed by SelectionDAG isel/emission code while hiding the implementation details in `InstrEmitter.cpp`.
- The header makes clear that debug emission is a first-class part of instruction emission, not a separate late pass.

Risks:
- Interface is intentionally stateful around one block and insertion point; misuse across blocks or stale `VRBaseMap` would be easy to get wrong.
- Many helpers depend on matching invariants between SDNode shape and `MCInstrDesc`; those contracts are implicit here and enforced in `.cpp`.

Study notes:
- Read this header before `InstrEmitter.cpp` to understand the main abstraction boundaries.
- The most important design clue is that `EmitNode` dispatches only on `Node->isMachineOpcode()`: everything else is organized around that binary split.
