# Research: sources/linux/tools/testing/radix-tree/benchmark.c

## Purpose
`benchmark.c` provides timing measurements for radix-tree insertion, tagging, tagged iteration, normal iteration, and deletion across several tree sizes and index strides. It is linked into the main radix-tree userspace test binary.

## Important APIs/Data Structures
- `benchmark_iter()` measures `radix_tree_for_each_tagged()` or `radix_tree_for_each_slot()` traversal time.
- `benchmark_insert()`, `benchmark_tagging()`, and `benchmark_delete()` time item insertion, tag setting, and item deletion.
- `benchmark_size()` creates a local `RADIX_TREE`, runs one benchmark set, kills the tree, and waits for RCU cleanup.
- `benchmark()` loops over size and step arrays and reports results with `printv()`.

## Control Flow
The public entry point is `benchmark()`. It announces the run, prints `RADIX_TREE_MAP_SHIFT`, then calls `benchmark_size()` for every size/step pair. Each benchmark inserts entries, tags them, times both iteration modes, deletes entries, and cleans up. If compiled with `BENCHMARK`, `benchmark_iter()` increases loop count for very fast traversals to get a more stable per-loop time.

## Dependencies
The file depends on the radix-tree API, slab/error compatibility headers, POSIX `clock_gettime(CLOCK_MONOTONIC)`, and the local `test.h` helpers such as `item_insert()`, `item_delete()`, `item_kill_tree()`, `printv()`, and `rcu_barrier()`.

## Integration Points
`main.c` calls `benchmark()` after functional tests. Benchmark output is gated by verbosity level 1 or 2 through `printv()`, so normal test runs may execute the timing code without printing every measurement unless verbosity is enabled.

## Risks
The measurements are coarse and affected by host scheduling, clock resolution, and whether `BENCHMARK` is defined. The `sink` variable prevents obvious compiler elimination but does not make this a rigorous microbenchmark. Large sizes such as `1 << 20` can make verbose runs slower.

## Test/Build Signals
Build success requires the local userspace radix-tree compatibility environment. Runtime signals are printed benchmark rows for insertion, tagging, iteration, and deletion at higher verbosity, followed by successful cleanup with no residual allocations after the main test harness reaches its final RCU barrier.
