# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMacroFusion.cpp

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMacroFusion.cpp`
- Purpose: defines a scheduler mutation that keeps specific producer/consumer pairs adjacent, mainly condition-register producers feeding VOPs that can shrink when `VCC` is readily available.
- Key symbols/deps/integration: `shouldScheduleAdjacent` checks `V_ADDC_U32_e64`, `V_SUBB_U32_e64`, `V_SUBBREV_U32_e64`, `V_CNDMASK_B32_e64` and uses named operand `src2`; exposed via `createAMDGPUMacroFusionDAGMutation()`.
- Risks/study notes: intentionally small pattern set, strictly scheduler-facing, and profitability hinges on later encoding shrink opportunities rather than immediate semantic effects.
