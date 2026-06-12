# Research: sources/linux/lib/test_vmalloc.c

## Purpose

`test_vmalloc.c` stress-tests and benchmarks vmalloc-family allocation paths under configurable concurrency. It covers fixed and random sizes, alignment constraints, fragmentation scenarios, per-CPU allocation, `kvfree_rcu()`, `vm_map_ram()`, huge vmalloc, and nonblocking allocation attempts.

## Important APIs and Data Structures

- Module parameters configure worker count, test order, repeat count, loop count, page count, huge allocation use, run-test bitmask, and per-CPU object count.
- `test_case_array[]` maps test names to functions and marks expected failures (`xfail`) for alignment-shift and no-block tests.
- `struct test_case_data` records passed, failed, xfailed, and average runtime per case.
- `struct test_driver` stores each worker task and its per-test data.
- Synchronization uses `DEFINE_STATIC_SRCU(prepare_for_test_srcu)`, `test_all_done_comp`, and `test_n_undone`.

## Control Flow

`vmalloc_test_init()` calls `do_concurrent_test()` and then returns `0` for built-in configuration or `-EAGAIN` for module runs. Configuration is clamped and per-worker state is allocated with `kvzalloc_objs()`. Worker kthreads block behind SRCU setup, optionally shuffle test order, apply `run_test_mask`, run each selected test `test_repeat_count` times, classify results against `xfail`, record average time, and signal completion. The parent waits with one-second timeouts to avoid hung-task noise, stops workers, prints per-worker summaries, and frees the driver array.

## Dependencies

The module depends on vmalloc internals, random numbers, kthreads, module parameters, completions, delays, memory management, RCU/SRCU, slab allocation, per-CPU allocation, and page allocation APIs.

## Integration Points

It exercises `vmalloc()`, `vmalloc_huge()`, `__vmalloc()`, `__vmalloc_node()`, `vfree()`, `__alloc_percpu()`, `free_percpu()`, `kvfree_rcu_mightsleep()`, `kvfree_rcu()`, `alloc_pages_bulk()`, `vm_map_ram()`, and `vm_unmap_ram()`. The run mask documents stable numeric IDs for selecting subsets.

## Risks

Default loop counts can be heavy, especially with multiple threads and fragmentation tests. Some cases are expected to fail; interpreting raw nonzero returns without the `xfail` flag will misclassify results. Allocation pressure may produce environment-dependent failures. `no_block_alloc_test()` deliberately attempts vmalloc under disabled preemption with nonblocking GFP flags, making it sensitive to allocator constraints.

## Test and Build Signals

Runtime summaries log pass, fail, xfail, repeat count, loop count, and average microseconds for each selected case per worker. For module builds, `-EAGAIN` is used to unload after testing. For built-in `CONFIG_TEST_VMALLOC`, the late init path returns `0`.
