# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMSelectionDAGInfo.h

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSelectionDAGInfo.h`
- Declares the ARM-specific SelectionDAG target-info class and the `ARMISD::NodeType` enum for custom nodes, including legalized vector-extension helpers and a bounded range of ARM-specific memory opcodes.
- Important symbols are `FIRST_MEMORY_OPCODE` / `LAST_MEMORY_OPCODE`, the NEON post-increment load/store node set, and `ARM_AM::getShiftOpcForNode`, which maps generic DAG shift opcodes to ARM addressing-mode shift kinds.
- This header is the contract consumed by the `.cpp` implementation and by `ARMSubtarget`; the synchronization risk is manual: enum values, memory-opcode bounds, verifier exceptions, and node-name handling all have to stay consistent with the generated node info and lowering code.
