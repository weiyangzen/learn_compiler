# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAGTargetInfo.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAGTargetInfo.h`
- Purpose: target customization interface for SelectionDAG lowering and instruction selection.
- Important symbols: `SelectionDAGTargetInfo` exposes hooks for target opcode naming/validation and target-specific lowering of libcalls/intrinsics like `memcpy`, `memmove`, `memset`, `memcmp`, `strcpy`, `strlen`, `memchr`, `strstr`, and `settag`.
- Dependencies: tightly coupled to `SelectionDAG`, `SDValue`, `MachineMemOperand` semantics, and generated node descriptions via `SDNodeInfo`.
- Integration role: the legalizer/lowering pipeline can ask the target for inline/custom DAG sequences; returning null `SDValue` or null pairs means “fall back to generic lowering/libcall”.
- `SelectionDAGGenTargetInfo` is the TableGen-backed adapter. It resolves target node names, memory-opcode classification (`SDNPMemOperand`), strict-FP flags (`SDNFIsStrictFP`), and structural verification from generated node descriptors.
- Risks: `isTargetMemoryOpcode()` must match node creation discipline because such nodes must be built with memrefs. Misreporting strict FP or FP exceptions can silently break constrained FP semantics.
