# Research: sources/llvm-project/clang/lib/Interpreter/OrcIncrementalExecutor.h

Source group: `group-004945-7cf63b13829a`
Grouped report: `Docs/researches/groups/group-004945-7cf63b13829a_research.md`

## `sources/llvm-project/clang/lib/Interpreter/OrcIncrementalExecutor.h`
- Purpose: declares the ORC-backed `IncrementalExecutor` subclass used by the interpreter.
- Important symbols/configuration: owns `std::unique_ptr<llvm::orc::LLJIT> Jit`, a referenced `ThreadSafeContext`, and per-PTU `ResourceTrackerSP`s; overrides `addModule`, `removeModule`, `runCtors`, `cleanUp`, `getSymbolAddress`, and `LoadDynamicLibrary`.
- Dependencies/integration: bridges Clang’s abstract incremental-execution interface to LLVM ORC APIs (`Core.h`, `ExecutionUtils.h`, `ExecutorAddress.h`, `SimpleRemoteEPC.h`).
- Risks/study notes: the protected constructor suggests alternate construction paths inside the subsystem; lifetime of `TSCtx` is external and must outlive the executor.
