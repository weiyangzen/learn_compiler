# Research: sources/llvm-project/llvm/examples/SpeculativeJIT/SpeculativeJIT.cpp

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/SpeculativeJIT/SpeculativeJIT.cpp`
Purpose: constructs a multi-layer Orc JIT that combines compile-on-demand, partitioning, and speculative compilation, then runs `main` from input IR files.
Important symbols/configuration: CLI opts `InputFiles`, `InputArgv`, `NumThreads`; `SpeculativeJIT::Create`; layers `RTDyldObjectLinkingLayer`, `IRCompileLayer`, `IRSpeculationLayer`, `IRPartitionLayer`, `CompileOnDemandLayer`; speculation runtime via `S.addSpeculationRuntime`; process symbol generator; `runAsMain`.
Dependencies: modern Orc C++ APIs, `SelfExecutorProcessControl`, `DynamicThreadPoolTaskDispatcher`, `ConcurrentIRCompiler`, `SectionMemoryManager`, thread pool support.
Integration role: high-level composition example for advanced Orc pipelines where first-call compilation can trigger predictive background compilation of likely callees.
Risks: `DefaultThreadPool CompileThreads` is only waited in destructor and is not obviously wired into compilation layers here; `TT` member is unused; `explodeOnLazyCompileFailure` exits process immediately; `Create` manually assembles many moving parts, so API drift risk is high.
Study notes: best read as a layer-stack example; the core design pattern is `lookup`/`addModule` over a preconfigured `ExecutionSession` and `MainJD`.
