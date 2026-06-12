# Research: sources/llvm-project/libcxx/include/__pstl/backends/libdispatch.h

## Purpose
Provides a CPU PSTL backend built on Apple libdispatch-style chunked execution. It supplies concrete `__cpu_traits` basis operations and maps PSTL algorithm tags to shared CPU algorithm templates.

## Important APIs/Data Structures
Important pieces are exported `__libdispatch::__dispatch_apply`, exported `__partition_chunks`, `__chunk_partitions`, `__dispatch_parallel_for`, `__cpu_traits<__libdispatch_backend_tag>`, and specializations for `__find_if`, `__for_each`, `__merge`, `__stable_sort`, `__transform`, `__transform_reduce`, `__any_of`, and `__fill`.

## Control Flow
Work is partitioned into chunks and executed through `__dispatch_apply`. Merge computes split ranges with `lower_bound`; transform-reduce allocates per-chunk values then reduces them; stable sort sorts chunks then repeatedly merges between source and temporary buffer.

## Dependencies
Depends on libdispatch ABI shims, atomics, allocators, destroy/construct helpers, move iterators, reduce/merge algorithms, CPU algorithm templates, and exception-guard utilities.

## Integration Points
Selected via `_LIBCPP_PSTL_BACKEND_LIBDISPATCH` and paired with the default backend. The exported ABI functions must be implemented in the library binary.

## Risks
Allocation failures return `nullopt` in some paths, but some allocations are direct and may rely on front-end termination rules. Stable sort has complex move-buffer ownership. Chunk partition correctness affects every parallel algorithm.

## Test/Build Signals
Tests should cover empty, one-chunk, multi-chunk ranges; allocation failure paths; stable-sort move-only and throwing types; merge boundary correctness; and ABI availability of dispatch helpers.
