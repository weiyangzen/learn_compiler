# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegAllocPBQP.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegAllocPBQP.h`
Defines the PBQP-based register allocation model and solver scaffolding. Important symbols are metadata helpers (`MatrixMetadata`, `AllowedRegVector`, `GraphMetadata`, `NodeMetadata`), `RegAllocSolverImpl`, `PBQPRAGraph`, `solve`, and `createPBQPRegisterAllocator`; dependencies include PBQP graph/math/reduction infrastructure plus `LiveIntervals`, `MachineBlockFrequencyInfo`, and `Register`. Integration role: alternative allocator building a PBQP graph of vreg/physreg options and interference costs. Risks/study notes: reduction-state monotonicity is asserted, allocatability is conservative, custom metadata updates are incremental and error-prone, and memory ownership uses pooled/unique structures that matter for ABI/perf.
