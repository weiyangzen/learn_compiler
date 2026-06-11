# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUBarrierLatency.cpp

Source group: `group-006430-4706f0cf7aa0`
Grouped report: `Docs/researches/groups/group-006430-4706f0cf7aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUBarrierLatency.cpp`
- Purpose: `ScheduleDAGMutation` that adds synthetic latency to specific barrier dependencies so the scheduler prefers to place independent work around fences and barrier waits.
- Important symbols/config:
  - CLI knob: `amdgpu-barrier-signal-wait-latency` (default 16).
  - Core helpers: `BarrierLatency`, `addLatencyToEdge`, `BarrierLatency::apply`.
  - Hardcoded fence latency: `FenceLatency = 2000`.
- Dependencies: `ScheduleDAGInstrs`, `SIInstrInfo` barrier classification, `GCNSubtarget`, sync-scope IDs from `LLVMContext`.
- Integration role: scheduler heuristic, not semantic lowering. It mutates dependency latencies for:
  - `ATOMIC_FENCE` barrier edges from relevant preceding loads.
  - `S_BARRIER_SIGNAL` -> `S_BARRIER_WAIT` edges.
- Risks:
  - Heuristic constants are architecture-sensitive and may over/under-bias scheduling.
  - Scope filtering ignores several sync scopes, including optionally `workgroup` on older targets.
  - Fence handling only considers predecessor loads, not broader memory patterns.
- Study notes: read as a post-DAG dependency tuning pass; the main logic is edge selection, not instruction semantics.
