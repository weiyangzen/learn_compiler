# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocEvictionAdvisor.cpp

Source group: `group-006299-59fe8ef2eeda`
Grouped report: `Docs/researches/groups/group-006299-59fe8ef2eeda_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocEvictionAdvisor.cpp`
- Purpose: implements advisor selection/plumbing for register-allocation eviction policy and the default eviction-cost logic used by greedy allocation.
- Important symbols:
  - CLI controls: `Mode` (`default`/`release`/`development`), `EnableLocalReassignment`, `EvictInterferenceCutoff`.
  - Provider/analysis classes: `DefaultEvictionAdvisorProvider`, `DefaultEvictionAdvisorAnalysisLegacy`, `RegAllocEvictionAdvisorAnalysis`.
  - Core advisor methods: `isUrgentEviction`, `DefaultEvictionAdvisor::shouldEvict`, `canEvictHintInterference`, `canEvictInterferenceBasedOnCost`, `tryFindEvictionCandidate`.
- Configuration/behavior:
  - Provider selection is lazy and mode-driven; development/release can fall back to default if unavailable.
  - Eviction uses a compound `EvictionCost` with broken-hint penalties and max interfering spill weight.
  - `EvictInterferenceCutoff` is a compile-time guardrail: too many interferences make a register unevictable.
  - Local one-MBB ranges are treated specially; when only searching for cheaper choices, evicting another local range is avoided unless local reassignment is enabled or possible.
- Dependencies:
  - `RAGreedy`, `AllocationOrder`, `LiveRegMatrix`, `MachineBlockFrequencyInfo`, `MachineLoopInfo`, `VirtRegMap`, `RegisterClassInfo`, target machine/context.
- Integration role:
  - Decouples greedy RA eviction heuristics from allocator core, enabling alternate trained/precompiled advisors without changing the allocator algorithm surface.
- Risks:
  - Heuristics are deliberately conservative around cascade numbers, fixed registers, and spill products; changing any one factor can destabilize convergence.
  - Cutoff-based bailouts trade allocation quality for compile-time control.
- Study notes:
  - `canEvictInterferenceBasedOnCost` is the main policy function to study; it combines liveness, hint preservation, cascade anti-loop logic, and local/global heuristics.
