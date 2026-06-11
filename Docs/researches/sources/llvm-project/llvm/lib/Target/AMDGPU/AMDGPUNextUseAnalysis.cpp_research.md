# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUNextUseAnalysis.cpp

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUNextUseAnalysis.cpp`
Purpose: implements the machine-level AMDGPU next-use analysis used to rank live virtual registers by estimated distance to their nearest future use, mainly for spill decisions.

Important symbols/configuration:
- CLI flags gate behavior and debug output: distance cache, JSON dumping, `graphics` vs `compute` preset, and four config toggles (`CountPhis`, `ForwardOnly`, `PreciseUseModeling`, `PromoteToPreheader`).
- `LiveRegUse` extends `UseDistancePair` with ordering, lane-mask helpers, and deterministic tie-breaking.
- `AMDGPUNextUseAnalysisImpl` is the core engine: instruction numbering, CFG/path metadata, inter-block distance DP, per-register use discovery, shortest-distance queries, and MI-local reuse cache.
- `PathInfo` caches reachability, forward reachability, loop-depth delta, block size, and weighted/unweighted shortest distances.
- Printer helpers emit JSON for per-instruction furthest uses, optional per-use distances, path tables, and cache metrics.

Dependencies/integration:
- Consumes `MachineFunction`, `MachineLoopInfo`, `MachineRegisterInfo`, `GCNRegPressure` live-reg sets, `LiveIntervals` for printer-mode liveness reconstruction, and AMDGPU subtarget/register info.
- Exposed through both legacy and new PM analysis passes plus dedicated printer passes.
- Registered elsewhere as machine-function analysis and printable pass.

Risks:
- Heavy reliance on mutable lazy caches (`InstrToId`, `Paths`, inter-block distance cache, last-MI distance cache); correctness depends on analysis being used on stable MIR.
- `getInstrId` renumbers an entire block on cache miss; comment notes partial renumbering TODO.
- Reachability/path logic mixes DFS-discovered edge kinds with later shortest-path tables; subtle loop/backedge cases are easy to regress.
- `PreciseUseModeling` and `PromoteToPreheader` materially change semantics; consumers must know which preset they want.
- Cache reuse logic is conservative but subtle for same-block uses and MI-dependent distances.

Study notes:
- The weighted model is split between `NextUseDistance::fromSize/applyLoopWeight` and loop-routing helpers like `calcDistanceThroughSubLoopUse` / `calcDistanceThroughLoopToOutsideLoopUse`.
- The analysis distinguishes instruction-relative vs instruction-invariant distances to enable cheap cache delta updates.
