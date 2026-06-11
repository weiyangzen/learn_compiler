# Research: sources/llvm-project/llvm/lib/CodeGen/MLRegAllocEvictAdvisor.cpp

Source group: `group-006288-fe4c3932567e`
Grouped report: `Docs/researches/groups/group-006288-fe4c3932567e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MLRegAllocEvictAdvisor.cpp`
- Purpose: implements ML-guided register-allocation eviction plus optional reward logging. Core logic lives in `MLEvictAdvisor`, with release and development providers/analyses wiring different `MLModelRunner` backends.
- Important symbols/config: `RA_EVICT_FEATURES_LIST` defines the tensor schema; `DecisionName` is `index_to_evict`; `MaxEvictionCount` limits repeated model-driven churn; interactive mode is controlled by `regalloc-evict-interactive-channel-base`. In development builds, `TrainingLog` and `ModelUnderTraining` enable logging/training runners.
- Dependencies/integration: tightly coupled to greedy RA internals (`RAGreedy`, `LiveRegMatrix`, `AllocationOrder`, `VirtRegMap`, `MachineBlockFrequencyInfo`, `MachineLoopInfo`). `tryFindEvictionCandidate` builds per-physreg feature columns, normalizes selected float features, evaluates the model, then maps the chosen column back to a register or “evict candidate itself”.
- Risks/study notes: legality filtering still mirrors the default heuristic for fixed regs, cascade ordering, spillability, and “done” stages, so the ML model chooses only among already-legal candidates. Compile-time risk is explicitly managed by `VirtRegEvictionCounts`; without that cap, an adversarial or poor model could thrash. Feature extraction caches per-live-range components, but correctness depends on stable RA/LIS state during advisor use. Development mode logging injects dummy zero rewards between observations, which is a notable training-data convention.
