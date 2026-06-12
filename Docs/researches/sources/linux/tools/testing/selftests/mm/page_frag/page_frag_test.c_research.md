# Research: sources/linux/tools/testing/selftests/mm/page_frag/page_frag_test.c

## Purpose
This kernel module stress-tests the page fragment allocator and free path. It pushes allocated fragments through a `ptr_ring` from one kthread and frees them from another, optionally requiring cacheline-aligned allocations.

## Important APIs/data structures
Global state includes `struct ptr_ring ptr_ring`, `struct page_frag_cache test_nc`, atomic thread count, completion, pushed/popped counters, and `force_exit`. Module parameters control iteration count, alignment mode, allocation length, and push/pop CPUs. The main APIs are `page_frag_cache_init()`, `page_frag_alloc()`, `page_frag_alloc_align()`, `page_frag_free()`, `ptr_ring_init()`, `__ptr_ring_produce()`, `__ptr_ring_consume()`, `kthread_create_on_cpu()`, and completion waits.

## Control flow
Module init validates parameters, initializes the page_frag cache and ring, creates push and pop kthreads on requested CPUs, wakes them, and waits for completion with 10-second progress checks. The push thread allocates fragments and enqueues them until `nr_test`; the pop thread consumes and frees until the same count. On completion, init logs duration, cleans up the ring/cache, and returns `-EAGAIN` so the module does not remain loaded.

## Dependencies
The module depends on in-kernel headers for page_frag cache, ptr_ring, kthreads, completions, cpumasks, and module parameters. It must be built as a kernel module by the adjacent Makefile and loaded on a kernel with active CPUs matching the parameters.

## Integration points
This is a kernel-space selftest rather than a userspace kselftest binary. It integrates with module load/unload as the test execution mechanism and reports via kernel logs and warnings.

## Risks
The push/pop counters are plain integers shared between kthreads, so the test is oriented toward stress and progress rather than precise lockless accounting proof. Invalid CPU parameters or allocation lengths return `-EINVAL`. Lack of progress triggers `WARN_ONCE()` and forced exit. Returning `-EAGAIN` after cleanup may look like module-load failure even when the test completed.

## Test/build signals
Build output is `page_frag_test.ko`. Runtime success is visible in kernel logs showing completed iteration count and duration without `page_frag_test failed` warnings.
