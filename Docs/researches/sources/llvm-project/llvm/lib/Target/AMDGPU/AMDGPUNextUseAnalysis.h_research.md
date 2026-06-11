# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUNextUseAnalysis.h

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUNextUseAnalysis.h`
Purpose: public API and data model for AMDGPU next-use analysis.

Important symbols/configuration:
- `NextUseDistance` wraps a signed 64-bit value with an `unreachable()` sentinel and loop-depth weighting via 7-bit left-shift per depth.
- Arithmetic/comparison operators make distances act like a scalar while preserving sentinel semantics.
- `AMDGPUNextUseAnalysis::Config` defines the four mode switches and two presets: `Graphics()` default and `Compute()`.
- Public APIs: `getReachableUses`, `getShortestDistance`, and `getNextUseDistances`.
- `UseDistancePair` is the lightweight result type shared with the implementation.

Dependencies/integration:
- Pulls in AMDGPU register/instruction info and machine-codegen analyses.
- Declares both legacy and new PM pass wrappers, plus printer passes.

Risks:
- Loop weighting saturates to `unreachable()` on large depths or multiplication overflow; callers comparing distances need to treat that as a real sentinel, not “very large but finite.”
- `getShortestDistance` only accepts prefiltered reachable uses; misuse could trip implementation assertions.

Study notes:
- The config comments are the clearest summary of the analysis’ behavior modes.
- The header intentionally exposes only spill-relevant queries; path tables and caching remain private.
