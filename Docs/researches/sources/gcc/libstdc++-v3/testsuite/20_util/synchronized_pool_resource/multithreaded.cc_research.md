# Research: sources/gcc/libstdc++-v3/testsuite/20_util/synchronized_pool_resource/multithreaded.cc

## Purpose
Stress-tests `std::pmr::synchronized_pool_resource` under concurrent allocation and cross-thread deallocation.

## Important APIs/data structures
- `std::pmr::synchronized_pool_resource`.
- `std::async`, `std::launch::async`.
- Testsuite helper `__gnu_test::memory_resource` for upstream allocation counting.
- Lambda helpers `do_alloc` and `do_dealloc`.

## Control flow
- Creates one synchronized pool resource backed by an instrumented upstream resource.
- Launches three async tasks that allocate pooled small blocks and one oversize block while performing extra same-thread pool traffic.
- After joining, it verifies all returned pointers are non-null and records upstream allocation count.
- It then deallocates small pooled blocks from different threads and checks no new upstream allocations occur.
- Finally, it deallocates the oversize block on another thread, verifies one upstream allocation disappears, calls `release()`, and checks complete cleanup.

## Dependencies
- Public headers: `<memory_resource>`, `<future>`.
- Testsuite headers: `testsuite_allocator.h`, `testsuite_hooks.h`.
- Requires thread library support and `gthreads`.

## Integration points
- Provides the synchronization-specific coverage that unsynchronized pool tests cannot.
- Uses upstream allocation counts to connect observable multithreaded behavior to the PMR implementation’s pooling strategy.

## Risks
- Async scheduling is nondeterministic; although assertions are count-based rather than order-based, races in a broken implementation may be intermittent.
- The test assumes oversize allocations are tracked as distinct upstream allocations and released individually.
- It exercises only a small concurrency pattern, not heavy contention or long-lived thread-local caches.

## Test/build signals
- `// { dg-do run { target c++17 } }` with `-pthread` and `dg-require-gthreads`.
- Runtime `VERIFY` checks catch synchronization bugs, missed cleanup, or incorrect upstream accounting.
