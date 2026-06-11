# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelLowering.h

Source group: `group-006511-37c11ba82aaf`
Grouped report: `Docs/researches/groups/group-006511-37c11ba82aaf_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelLowering.h`
- Purpose: declares `HexagonTargetLowering`, the Hexagon `TargetLowering` specialization that bridges generic LLVM SelectionDAG legalization/call lowering with Hexagon-specific DAG nodes, calling conventions, memory rules, atomics, and HVX vector behavior.
- Important symbols/configuration: core state is `VarArgsFrameOffset`, `HTM`, and `Subtarget`. Public overrides cover call/return lowering, custom op lowering (`LowerOperation`, `LowerOperationWrapper`, `ReplaceNodeResults`), legality queries, addressing modes, inline asm constraints, atomic expansion, and post-isel adjustment. The header also exposes a large HVX-specific private API for vector/predicate splitting, widening, type reshaping, custom multiply/convert sequences, and DAG combines.
- Dependencies: tightly coupled to LLVM codegen interfaces (`SelectionDAG`, `TargetLowering`, `ISD`, `MachineInstr`, `MachineMemOperand`, calling-conv/IR types) plus Hexagon target descriptors and `HexagonSubtarget`.
- Integration role: this is the contract layer for the Hexagon backend. The corresponding `.cpp` files implement these hooks, and LLVM’s generic legalizer/isel pipeline calls into this class whenever Hexagon needs non-default lowering or legality decisions.
- Risks and study notes: the surface area is large and subtarget-sensitive, especially around HVX predicates (`i1` vectors), vector-pair handling, TL wrapper nodes (`TL_EXTEND`/`TL_TRUNCATE` helpers), and split/widen decisions. Study by grouping methods into scalar ABI/calls, generic DAG legality, HVX helpers, and DAG-combine/legalization wrappers rather than reading alphabetically.
