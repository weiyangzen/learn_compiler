# Research: sources/linux/tools/testing/selftests/net/bench/page_pool/bench_page_pool_simple.c

## Purpose
This kernel module benchmarks simple page_pool allocation and return paths. It measures baseline loop, atomic increment, lock cost, and three page_pool paths: direct recycle, ptr_ring return, and slow return to the page allocator.

## Important APIs/Data Structures
Important module parameters are `run_flags` and `loops`. `enum benchmark_bit` selects benchmark groups. `enum test_type` selects fast path, ptr_ring, or page allocator behavior. The code uses `struct page_pool_params`, `page_pool_create`, `page_pool_alloc_pages`, `page_pool_recycle_direct`, `page_pool_put_page`, and timing helpers from `time_bench.h`.

## Control Flow
Module init validates `loops <= U32_MAX`, then `run_benchmark_tests()` conditionally invokes `time_bench_loop()` for each selected benchmark. `time_bench_page_pool()` creates a page_pool, pre-fills the ptr_ring, times repeated allocation and return behavior, and destroys the pool. Module exit only logs unload when verbose.

## Dependencies
It depends on kernel page_pool APIs, module infrastructure, interrupt/softirq state helpers, and the local `time_bench` implementation.

## Integration Points
It links with `time_bench.o` into `bench_page_pool.ko` via the page_pool Makefile. `test_bench_page_pool.sh` loads the module and parses dmesg output.

## Risks
The benchmark runs outside softirq context and explicitly warns that the true page_pool fast path cannot be activated. Very large loop counts are rejected. Timing results are hardware and CPU-state sensitive.

## Test/Build Signals
Success emits `pr_info` lines with `Type:no-softirq-page_pool01/02/03 Per elem:` and baseline timing. Build success requires page_pool helper headers and module build support.
