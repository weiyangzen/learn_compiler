# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSelectionDAGInfo.cpp

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonSelectionDAGInfo.cpp`
Purpose: target SelectionDAG info implementation providing node-name lookup, target-node verification exceptions, and memcpy lowering customization. Important symbols are `HexagonGenSDNodeInfo`, `getTargetNodeName`, `verifyTargetNode`, and `EmitTargetCodeForMemcpy`.

Dependencies/integration: uses `HexagonISD` node enum, `SelectionDAG`, subtarget long-call settings, and libcall plumbing through `RTLIB::HEXAGON_MEMCPY_LIKELY_ALIGNED_MIN32BYTES_MULT8BYTES`. Risks/study notes: custom memcpy lowering only triggers for constant-size, aligned, non-inlineable copies of size at least 32 and divisible by 8, and it silently falls back if the libcall implementation is unsupported.
