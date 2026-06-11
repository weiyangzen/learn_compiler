# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRegisterInfo.cpp

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRegisterInfo.cpp`
Purpose: concrete target register-info implementation covering reserved/caller/callee-saved sets, frame-index elimination, coalescing policy, frame/stack register selection, and pseudo-to-real subregister mapping. Important symbols include hidden tuning knobs `hexagon-frame-index-search-range` and `hexagon-frame-index-reuse-limit`, plus logic for fake HVX pair-order registers (`VF*`, `VFR*`) and reserved architectural/system/guest registers.

Dependencies/integration: works with `HexagonMachineFunctionInfo`, `HexagonSubtarget`, `HexagonFrameLowering`, `LiveIntervals`, `LiveRegUnits`, and generated register classes from TableGen. Risks/study notes: frame-index elimination aggressively reuses synthesized `A2_addi` bases and rewrites vector offsets for HVX addressing limits, so correctness depends on offset validity and liveness checks; `shouldCoalesce` explicitly avoids extending HVX pair live ranges across calls to reduce costly pair spills.
