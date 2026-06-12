# Research: sources/llvm-project/bolt/include/bolt/Core/ParallelUtilities.h

## Purpose
`ParallelUtilities.h` declares helper APIs for running work over BOLT binary functions with optional threading and scheduling heuristics. It centralizes use of LLVM's thread pool and provides a variant that assigns unique MC annotation allocators to parallel tasks.

## Important APIs and Data Structures
The file declares external command-line options `ThreadCount`, `NoThreads`, and `TaskCount`. Function types include `WorkFuncTy`, `WorkFuncWithAllocTy`, and `PredicateTy`. `SchedulingPolicy` describes cost models based on function count, non-skipped count, instruction count, instruction-count squared, basic-block count, and basic-block-count squared.

Public APIs are `getThreadPool`, `runOnEachFunction`, and `runOnEachFunctionWithUniqueAllocId`.

## Control Flow
Callers choose a scheduling policy, work callback, optional skip predicate, log name, sequential override, and tasks-per-thread count. The utility partitions eligible functions, schedules work on the managed thread pool unless threading is disabled, and can allocate a distinct annotation allocator ID for each task when the callback creates annotations.

## Dependencies
The header depends on `MCPlusBuilder`, LLVM command-line support, LLVM thread pools, `BinaryContext`, and `BinaryFunction`.

## Integration Points
Many BOLT passes use these utilities to process functions in parallel. The allocator-ID variant integrates directly with `MCPlusBuilder` annotation allocation to avoid concurrent writes to shared annotation arenas.

## Risks
Scheduling cost estimates are only heuristics; poor estimates can imbalance work. Work callbacks must still be thread-safe for all shared state they touch. Creating annotations in parallel without unique allocator IDs is explicitly risky. The file has a top-level `using namespace llvm;`, which is unusual in headers and can affect namespace pollution.

## Test and Build Signals
Signals include parallel pass determinism tests, threaded BOLT runs, and sanitizers for races. Runtime differences between `--no-threads` and threaded modes are important indicators. Build failures can follow LLVM `ThreadPoolInterface` API changes.
