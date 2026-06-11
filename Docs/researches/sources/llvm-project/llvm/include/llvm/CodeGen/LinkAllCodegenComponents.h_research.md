# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LinkAllCodegenComponents.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LinkAllCodegenComponents.h`
- Purpose: same pattern as above, but for core codegen components such as register allocators and DAG schedulers.
- Important symbols: anonymous-namespace `ForceCodegenLinking`, references to allocator factories (`createFastRegisterAllocator`, `createGreedyRegisterAllocator`, etc.) and scheduler factories (`createBURRListDAGScheduler`, `createDefaultScheduler`, etc.).
- Dependencies: `Passes.h`, `SchedulerRegistry.h`, `TargetMachine.h`, `AlwaysTrue.h`.
- Integration role: ensures target-independent codegen passes/registeries are linked into tools that depend on dynamic registration.
- Risks/invariants: side-effect/linker-retention pattern is deliberate and fragile by design; correctness depends on these factory references staying sufficient to pull in registration globals.
- Study notes: useful when tracing why otherwise “unused” pass implementations still end up in binaries.
