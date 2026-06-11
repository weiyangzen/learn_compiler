# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CompileUtils.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CompileUtils.h`
Collects IR-to-object compiler helpers: `irManglingOptionsFromTargetOptions`, `SimpleCompiler`, `TMOwningSimpleCompiler`, and `ConcurrentIRCompiler`. Dependencies are `IRCompileLayer.h`, `JITTargetMachineBuilder.h`, `Layer.h`, forward declarations for `TargetMachine`, `ObjectCache`, `Module`, and `MemoryBuffer`; integration-wise these are the standard compile functors consumed by ORC compile layers. Study notes: `SimpleCompiler` is single-thread/context oriented and can use `ObjectCache`, `ConcurrentIRCompiler` recreates `TargetMachine` per compile for thread safety, and the biggest correctness risks are cache invalidation and target-option/mangling mismatches.
