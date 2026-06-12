# Research: sources/gcc/libstdc++-v3/testsuite/20_util/synchronized_pool_resource/allocate.cc

## Purpose
Validates allocation, deallocation, upstream interaction, oversize handling, and alignment guarantees of `std::pmr::synchronized_pool_resource`.

## Important APIs/data structures
- `std::pmr::synchronized_pool_resource`, `std::pmr::memory_resource`, `std::pmr::pool_options`.
- Testsuite helper `__gnu_test::memory_resource` with allocation counting.
- Local `nullable_memory_resource` used to prove operations do not spuriously touch the upstream resource.
- `VERIFY` and `std::memset` for runtime checks and writable-memory probes.

## Control flow
- `test01()` allocates two 1-byte pooled blocks, checks that upstream allocation count stabilizes after pool creation, and verifies deallocation returns blocks to the pool rather than upstream.
- `test02()` allocates small blocks, nulls the upstream pointer, and confirms reuse/deallocate paths do not require replenishment or upstream deallocation while blocks remain pooled.
- `test03()` exercises oversize allocations larger than `largest_required_pool_block`, verifying they produce separate upstream allocations and are released individually; a second scope confirms destructor-driven `release()`.
- `test04()` checks explicit alignment for pooled and oversize allocations by validating pointer modulus for 64, 128, 256, and 1024-byte alignments.
- `main()` runs all four scenarios.

## Dependencies
- Public headers: `<memory_resource>`, `<cstring>`.
- Testsuite headers: `testsuite_allocator.h`, `testsuite_hooks.h`.
- Thread-capable target when `-pthread` is available, plus `dg-require-gthreads`.

## Integration points
- Core behavioral test reused verbatim by `allocate_single.cc`.
- Exercises libstdc++’s PMR pool implementation through the generic `memory_resource` contract and testsuite allocator instrumentation.
- Covers both pooled paths and direct upstream allocation paths.

## Risks
- Counting assumptions such as “allocation count stays constant” depend on pool bootstrap strategy and could fail if implementation internals change while remaining conforming.
- The null-upstream trick is intentionally invasive; it relies on the implementation not dereferencing upstream in code paths that should be pool-local.
- Alignment checks cast pointers to `uintptr_t` and assume strict modulus semantics on the target.

## Test/build signals
- `// { dg-do run { target c++17 } }`, optional `-pthread`, and `dg-require-gthreads` mark this as a threaded-capable C++17 runtime test.
- `VERIFY` failures expose semantic regressions in pool bookkeeping or alignment.
- Allocation-count assertions provide indirect but strong signals about upstream-resource traffic.
