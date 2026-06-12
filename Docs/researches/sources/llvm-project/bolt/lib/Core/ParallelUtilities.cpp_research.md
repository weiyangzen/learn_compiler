# Research: sources/llvm-project/bolt/lib/Core/ParallelUtilities.cpp

## Purpose

This file implements BOLT helpers for running work over all `BinaryFunction` objects either sequentially or through a shared thread pool. It estimates per-function work cost, partitions the function map into roughly equal-cost blocks, and optionally assigns each block a unique MC annotation allocator id.

## Important APIs and Data Structures

- Command-line options `-thread-count`, `-no-threads`, and `-tasks-per-thread` control parallelism.
- `getThreadPool` lazily creates a process-wide `DefaultThreadPool` or `SingleThreadExecutor`.
- `runOnEachFunction` runs `WorkFuncTy` over non-skipped functions.
- `runOnEachFunctionWithUniqueAllocId` runs `WorkFuncWithAllocTy` with a distinct allocator id per scheduled block.
- `SchedulingPolicy` values include trivial, constant, instruction-linear/quadratic, and basic-block-linear/quadratic cost models.
- `PredicateTy SkipPredicate` lets callers omit functions from both cost estimation and work execution.

## Control Flow

For sequential execution or `-no-threads`, the helpers call a local `runBlock` over the full `BinaryContext::getBinaryFunctions()` map. For threaded execution they estimate total cost, compute a target block cost from `TasksPerThread * ThreadCount`, walk the ordered function map accumulating cost, and submit a task each time the threshold is reached. After submitting the final block, they wait for the pool.

The unique-allocator variant creates a read/write mutex that initially blocks worker execution while tasks and allocator ids are prepared. It ensures each allocator id exists via `MCPlusBuilder::initializeNewAnnotationAllocator`, submits blocks with successive ids, unlocks the mutex, and waits.

## Dependencies

The implementation depends on `ParallelUtilities.h`, `BinaryContext`, `BinaryFunction`, `MCPlusBuilder` allocator APIs, LLVM `ThreadPool`, `RWMutex`, `Timer`, command-line support, and LLVM hardware-concurrency helpers.

## Integration Points

BOLT passes use these helpers to parallelize analyses and transformations over the global function map. The unique-allocator path integrates with MC instruction annotations, letting parallel workers allocate annotation payloads without sharing an allocator id. Timers named by `LogName` are active under LLVM debug timing.

## Risks

The thread pool is a singleton; the first call's thread-count choice controls later use. Work functions must be thread-safe with respect to shared `BinaryContext` state. Cost uses `unsigned` and can overflow for quadratic policies on very large functions. If all non-skipped functions have zero estimated cost, the code switches to trivial scheduling and warns. Block partitioning can still submit an empty final block when the last threshold falls at the end.

## Test and Build Signals

Tests should cover forced sequential execution, `-no-threads`, each scheduling policy, skip predicates, zero-cost fallback, deterministic processing of all unskipped functions, and unique allocator id creation. Thread-safety issues are best exposed with TSAN or stress tests using annotation-allocating work functions.
