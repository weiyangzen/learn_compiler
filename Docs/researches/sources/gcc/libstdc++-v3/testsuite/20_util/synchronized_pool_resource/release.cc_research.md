# Research: sources/gcc/libstdc++-v3/testsuite/20_util/synchronized_pool_resource/release.cc

## Purpose
Validates `std::pmr::synchronized_pool_resource::release()` and destructor cleanup across empty, pooled, oversize, and null-upstream-adjacent scenarios.

## Important APIs/data structures
- `std::pmr::synchronized_pool_resource`.
- Testsuite `__gnu_test::memory_resource`.
- Local `nullable_memory_resource`.
- `pool_options` for forcing oversize and mixed pool states.

## Control flow
- `test01()` calls `release()` repeatedly before and after a small allocation and checks upstream allocation count returns to zero every time.
- `test02()` calls `release()` on a resource backed by a nullable upstream, then nulls the upstream pointer and calls `release()` again to prove it does not dereference upstream unnecessarily.
- `test03()` relies on destructor-triggered `release()` across four scopes: empty resource, small pooled allocation, oversize allocation, and mixed pooled-plus-oversize allocations.
- `main()` runs all three tests.

## Dependencies
- Public header: `<memory_resource>`.
- Testsuite headers: `testsuite_allocator.h`, `testsuite_hooks.h`.
- Thread-capable target and `gthreads`.

## Integration points
- Pairs with `allocate.cc` to cover the lifecycle end of pool-managed memory.
- The destructor scopes verify behavior that many PMR clients depend on implicitly.
- Reused by `release_single.cc`.

## Risks
- Like other PMR tests here, allocation-count assertions depend on libstdc++’s chosen bookkeeping strategy.
- The nullable upstream case is a strong regression probe but relies on intentionally invalid state after initial setup.
- Destructor-based validation can be harder to localize if multiple allocations occur in one scope.

## Test/build signals
- `// { dg-do run { target c++17 } }`, `-pthread` where available, and `dg-require-gthreads`.
- Runtime `VERIFY` checks validate idempotent `release()` and complete upstream cleanup.
