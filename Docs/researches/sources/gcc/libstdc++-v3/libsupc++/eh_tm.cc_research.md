# Research: sources/gcc/libstdc++-v3/libsupc++/eh_tm.cc

## Purpose
Implements transactional-memory cleanup hooks so aborted transactions can release unthrown, propagating, and caught exception state without running the full normal unwinding protocol.

## Important APIs/Data Structures
Key exported or locally significant symbols are _Unwind_Exception, __cxa_refcounted_exception, __cxa_dependent_exception, __cxa_free_dependent_exception, __cxa_free_exception, __cxa_allocate_exception, __cxa_throw, __cxa_begin_catch, and 6 more. Visible dependencies include <cstdlib>, "unwind-cxx.h", "eh_atomics.h".

## Control Flow
Cleanup starts from optional unthrown, propagating, and caught exception inputs. It frees the unthrown object, deletes any propagating exception records, then simulates repeated `__cxa_end_catch` effects on the catch stack without running the normal landing-pad path inside a transaction.

## Dependencies
Direct includes are <cstdlib>, "unwind-cxx.h", "eh_atomics.h". Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
