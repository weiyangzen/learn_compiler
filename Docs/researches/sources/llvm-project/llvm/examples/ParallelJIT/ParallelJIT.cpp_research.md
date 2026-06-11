# Research: sources/llvm-project/llvm/examples/ParallelJIT/ParallelJIT.cpp

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/ParallelJIT/ParallelJIT.cpp`
Purpose: stress-tests thread-safe JIT execution by compiling two IR-built functions and invoking them from three threads released simultaneously.
Important symbols/configuration: IR builders `createAdd1` and `CreateFibFunction`; `threadParams`; synchronization helper `WaitForThreads`; thread entry `callFunc`; `EngineBuilder(std::move(Owner)).create()`.
Dependencies: legacy `ExecutionEngine`, `MCJIT`, LLVM IR C++ APIs, pthreads.
Integration role: validation example for concurrency around `runFunction`, not for modern Orc layer composition.
Risks: no null-check on `ExecutionEngine*`; thread return value casts integers through `void *`, which is non-portable beyond intptr-sized values; recursive `fib(42)` is intentionally expensive and may dominate timing; synchronization class uses manual pthread APIs with asserts instead of robust error handling.
Study notes: the `WaitForThreads` barrier is the real testing mechanism; it tries to maximize simultaneous first entry into JIT compilation/execution.
