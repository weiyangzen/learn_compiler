# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSelectionDAGInfo.h

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSelectionDAGInfo.h`
- Purpose: declares AMDGPU SelectionDAG target-info support and the AMDGPU-specific ISD opcode enum additions.
- Important symbols: `namespace AMDGPUISD { enum NodeType ... }` defines manual target DAG nodes beyond generated ones, and `class AMDGPUSelectionDAGInfo` overrides combine policy, node naming, and verification hooks.
- Notable policy: `disableGenericCombines` disables generic DAG combines at `-O0` specifically to preserve debuggability.
- Dependencies: `SelectionDAGTargetInfo.h` and generated `AMDGPUGenSDNodeInfo.inc`.
- Integration role: this is the contract layer between AMDGPU target lowering and LLVM SelectionDAG infrastructure.
- Risks: enum values start at `GENERATED_OPCODE_END`; ordering stability matters for consistent opcode identity across generated/manual code.
- Study notes: read alongside the `.cpp`; the header gives the list of custom opcodes worth recognizing in AMDGPU DAG traces.
