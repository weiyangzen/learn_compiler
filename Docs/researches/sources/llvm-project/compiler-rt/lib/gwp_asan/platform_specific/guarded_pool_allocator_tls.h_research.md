# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/guarded_pool_allocator_tls.h

## Purpose
This header defines GWP-ASan's packed thread-local allocator state and the default accessor for it.

## Important APIs/Data Structures
`ThreadLocalPackedVariables` contains `RandomState`, a 31-bit `NextSampleCounter`, and a one-bit `RecursiveGuard`. `getThreadLocals()` returns a pointer to an initial-exec TLS instance unless a platform override header is supplied.

## Control Flow
Allocator sampling decrements `NextSampleCounter`, PRNG updates mutate `RandomState`, and recursion checks use `RecursiveGuard` to fall back to the supporting allocator during unsafe nested allocation paths.

## Dependencies
It depends on `definitions.h` and `<stdint.h>`. It can include `GWP_ASAN_PLATFORM_TLS_HEADER` as an override.

## Integration Points
`GuardedPoolAllocator::shouldSample`, PRNG seeding, allocation/deallocation recursion guards, and test-only uninitialization all use this TLS state.

## Risks
The struct is asserted to fit in 8 bytes for cache efficiency; field changes affect hot paths. Incorrect TLS model selection can break loader compatibility or performance.

## Test/Build Signals
Allocator tests indirectly validate sampling and recursion behavior. The static assert validates packed size at compile time.
