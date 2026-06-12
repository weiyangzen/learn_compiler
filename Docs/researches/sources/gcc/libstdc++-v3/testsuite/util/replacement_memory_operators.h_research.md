# Research: sources/gcc/libstdc++-v3/testsuite/util/replacement_memory_operators.h

## Purpose
Overrides global `operator new` and `operator delete` for selected tests, while tracking allocation/deallocation counts and providing allocator probes that verify whether a tested allocator uses global allocation functions.

## Important APIs/Data Structures
- `__gnu_test::counter` stores `_M_count`, increment/decrement totals, and an exception-on-destruction flag.
- `counter::scope` temporarily resets the live-count view for localized checks.
- `check_new<Alloc, uses_global_new>` and `check_delete<Alloc, uses_global_delete>` allocate via an allocator and verify whether the global counters change.
- Global `operator new`, `operator delete`, and sized delete print status messages and update the counter.

## Control Flow
- Global `operator new` allocates with `std::malloc`, increments the counter, and may throw `std::bad_alloc`.
- Global `operator delete` frees memory, decrements the counter, and prints whether all memory has been released.
- `counter`'s destructor throws `counter_error` if live allocations remain and throwing is enabled.
- Probe helpers allocate/deallocate through an allocator and compare counter movement against the expected boolean template argument.

## Dependencies
- Standard exception and allocation headers.
- `testsuite_hooks.h` for `VERIFY` and portability macros.

## Integration Points
- Intended for test binaries that include this header as a translation-unit-wide override of global allocation behavior.
- Complements allocator tests in `testsuite_allocator.h` by checking whether allocators route through global new/delete.
- The printed messages make it useful for manual debugging as well as automated verification.

## Risks
- Defining global `operator new/delete` in a header is invasive and must be tightly controlled to avoid multiple-definition problems or unintended cross-test interactions.
- Throwing from `counter`'s destructor is dangerous in general, though guarded for tests and disabled when exceptions are unavailable.
- The debug `printf` calls can perturb timing-sensitive tests.

## Test/Build Signals
- Runtime signals include printed allocation messages, counter checks, and potential `logic_error` or `counter_error` exceptions.
- Build success depends on the test binary intentionally linking exactly one set of these overrides.
- The helper templates encode expected allocator behavior as compile-time booleans, making failures explicit.
