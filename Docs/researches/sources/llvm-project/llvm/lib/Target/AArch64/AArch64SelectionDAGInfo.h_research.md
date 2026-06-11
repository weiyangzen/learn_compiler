# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SelectionDAGInfo.h

Source group: `group-006419-4ac220bb51f1`
Grouped report: `Docs/researches/groups/group-006419-4ac220bb51f1_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SelectionDAGInfo.h`
- Purpose: declares the `AArch64SelectionDAGInfo` target hook class used by SelectionDAG lowering.
- Important symbols/config:
  - Includes generated SDNode enum definitions via `AArch64GenSDNodeInfo.inc`.
  - Class `AArch64SelectionDAGInfo : public SelectionDAGGenTargetInfo` overrides:
    - `verifyTargetNode`
    - `EmitTargetCodeForMemcpy`
    - `EmitTargetCodeForMemset`
    - `EmitTargetCodeForMemmove`
    - `EmitTargetCodeForMemchr`
    - `EmitTargetCodeForSetTag`
  - Also exposes helper methods `EmitMOPS` and `EmitStreamingCompatibleMemLibCall`.
- Dependencies/integration:
  - Bridges generic SelectionDAG infrastructure with AArch64-specific lowering in the `.cpp`.
  - Pulls in `SelectionDAGTargetInfo` and runtime libcall enums.
- Risks:
  - The public helper surface is broader than the virtual overrides, so changes in `.cpp` semantics can affect both direct and override-based call paths.
  - Header comments are minimal; most semantics live in implementation.
- Study notes:
  - This file is a compact map of which lowering hooks AArch64 customizes.
  - The method signatures show which operations care about `MachinePointerInfo`, alignment, volatility, and explicit size operands.
