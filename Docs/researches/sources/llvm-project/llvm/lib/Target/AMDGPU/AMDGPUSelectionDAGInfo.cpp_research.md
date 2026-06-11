# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSelectionDAGInfo.cpp

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSelectionDAGInfo.cpp`
- Purpose: implements AMDGPU-specific `SelectionDAGGenTargetInfo` customizations for node naming and verifier exceptions.
- Construction: `AMDGPUSelectionDAGInfo` is initialized from generated node metadata in `AMDGPUGenSDNodeInfo.inc`.
- `getTargetNodeName`: supplies names for AMDGPUISD opcodes that are not fully covered by generated `.td` node info, including manual cases like `WAVE_ADDRESS`, `MAD_*`, `BUILD_VERTICAL_VECTOR`, and R600-only nodes generated from AMDGPU enums.
- `verifyTargetNode`: suppresses generic verifier complaints for specific AMDGPU nodes (`IF`, `ELSE`, `LOOP`, `LDS`) whose operand/result types intentionally differ from the generic expectations.
- Dependencies: generated SDNode info include, `AMDGPUISD::NodeType` enum from the header/base include.
- Integration role: improves debug/readability of DAG dumps and keeps target DAG verification usable despite known target-specific typing exceptions.
- Risks: verifier exemptions are narrow but effectively whitelist mismatches; if node semantics change and this file is not updated, real issues may be masked or false positives may reappear.
- Study notes: useful when reading SelectionDAG dumps or investigating target-node verifier failures.
