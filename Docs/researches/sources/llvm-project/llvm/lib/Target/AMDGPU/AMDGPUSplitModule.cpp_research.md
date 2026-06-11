# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSplitModule.cpp

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSplitModule.cpp`
- Purpose: implements AMDGPU-specific module partitioning for parallel FullLTO codegen, with a graph/search model tuned to AMDGPU call/resource behavior rather than generic LLVM splitting.
- Major components:
  - cost analysis via `calculateFunctionCosts` using `TargetTransformInfo` code-size costs;
  - `SplitGraph` over functions with `DirectCall` and `IndirectCall` edges;
  - `SplitProposal` scoring partitions by total duplicated cost and largest-partition bottleneck;
  - `RecursiveSearchSplitting` exploring placement of dependency clusters across partitions.
- AMDGPU-specific graph behavior: kernels/entry functions are non-copyable graph roots; indirect-call edges are only followed from entry kernels because AMDGPU resource usage for indirect calls depends on all potentially callable functions.
- Important configuration knobs: search depth, “large function” merge thresholds, externalization toggles for globals/address-taken locals, DOT/summary outputs, and debug-only lock/proposal tracing.
- Externalization strategy: local functions with taken addresses, local globals, and local aliases are promoted to external+hidden to avoid invalid hidden undefined refs or duplicated initializers across partitions.
- Partition materialization: chosen `SplitProposal` drives `CloneModule`; functions are included per partition bitvector, aliases follow aliasees, and non-function globals are imported into the first non-empty module or conservatively duplicated when needed.
- Dependencies: `CallGraph`, `TargetTransformInfo`, cloning utilities, graph traits/DOT output, AMDGPU calling-convention helpers, and resource-usage assumptions encoded in the split graph rules.
- Integration role: last-stage module transformer that emits multiple linkable modules through a callback, intended for parallel backend execution.
- Risks: search is bounded but potentially exponential; proposal scoring is intentionally simple; correctness depends on graph abstraction being sufficient for all visibility/resource constraints. Indirect-call handling via metadata/CallGraph fallback is conservative and incomplete metadata parsing invalidates the optimistic path.
- Study notes: the file comment and `SplitGraph::buildGraph` explain the AMDGPU motivation best; the rest is mostly search and cloning mechanics around that model.
