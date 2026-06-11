# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAGNodes.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAGNodes.h`
- Purpose: core type system for SelectionDAG IR. Defines `SDValue`, `SDUse`, `SDNode`, many concrete node subclasses, constant/vector helpers, memory-node families, and graph/printing utilities used from DAG construction through instruction selection and lowering.
- Important symbols: `SDVTList` interns result-type lists; `SDValue` is `(SDNode*, result-index)` and forwards most node queries; `SDUse` maintains def-use lists; `SDNodeFlags` carries IR-derived nowrap/fast-math/inbounds/etc. flags into backend DAG nodes.
- `SDNode` packs opcode, result types, operands, use-list, debug location, IDs, and subclass bitfields into a compact base. The bitfield union is layout-sensitive and shared across many subclasses (`LoadSDNodeBits`, `StoreSDNodeBits`, etc.), so widening fields or changing packing is ABI-sensitive inside LLVM.
- Memory/integration role: `MemSDNode` and descendants encode `MachineMemOperand` metadata, atomics, alignments, AA/range metadata, volatility, VP/masked/gather/scatter forms, and are the bridge from legalized DAG memory ops to MachineInstr selection.
- Other notable node families: constants (`ConstantSDNode`, `ConstantFPSDNode`), address-like nodes (`GlobalAddressSDNode`, `FrameIndexSDNode`, `BlockAddressSDNode`, `ExternalSymbolSDNode`), vector nodes (`ShuffleVectorSDNode`, `BuildVectorSDNode`), and machine/selection artifacts (`MachineSDNode`, `HandleSDNode`, `PseudoProbeSDNode`).
- Risks: many APIs assume exact operand numbering by opcode; helper methods like `getBasePtr()`/`getMask()` are brittle if opcode forms change. `HandleSDNode` and `MachineSDNode` deliberately bypass normal ownership/lifetime patterns. DenseMap sentinels reserve `ResNo == -1/-2`, so `SDValue` result numbers are constrained.
- Study notes: start from `SDNode`/`SDValue`/`MemSDNode`, then read the node-class hierarchies by opcode family. The `ISD::*` helpers near the end show which node predicates/normal forms downstream combines expect.
