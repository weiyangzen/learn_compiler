# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNRegPressure.h

Source group: `group-006450-f7fad8adcaf4`
Grouped report: `Docs/researches/groups/group-006450-f7fad8adcaf4_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNRegPressure.h`
- Purpose: declares the AMDGPU register-pressure model, occupancy-aware comparison API, pressure targets, live-register trackers, utility queries, and the debug printer pass.
- Important symbols: `GCNRegPressure` stores counts for regular and tuple register pressure in a fixed `Value` array. `getVGPRNum(bool UnifiedVGPRFile)` and `getUnifiedVGPRNum(...)` encode the key target-specific distinction between unified and non-unified vector files. `GCNRPTarget` models “what pressure do we need to get under” and exposes benefit/satisfaction queries used by later optimizations. `GCNRPTracker` is the common base for upward/downward trackers; `GCNUpwardRPTracker` and `GCNDownwardRPTracker` expose traversal APIs tailored to backward and forward scheduling. Template helpers `getLiveRegMap` and `getRegPressure` let callers build region/live snapshots generically.
- Dependencies: includes `GCNSubtarget.h`, `LiveIntervals`, and generic `RegisterPressure`. Public APIs expose `MachineFunction`, `MachineInstr`, `LaneBitmask`, `SlotIndex`, and `Printable`.
- Integration role: this header is the contract consumed by AMDGPU scheduling and other register-pressure-sensitive passes. It centralizes the target-specific notion of “better pressure” rather than leaving that to generic scheduler pressure sets.
- Risks: API contracts assume virtual-register/LIS availability in many paths; misuse with stale `LiveIntervals` or wrong slot positions will silently skew pressure. The `GCNRegPressure` semantics are not raw register counts only; tuple weights and unified-VGPR aggregation matter and must be interpreted consistently by callers.
- Study notes: the most important conceptual split is between raw counts (`getSGPRNum`, `getArchVGPRNum`, `getAGPRNum`) and scheduler-effective counts (`getVGPRNum`, `less`, `GCNRPTarget`). The tracker APIs make more sense after reading the `.cpp` implementations.
