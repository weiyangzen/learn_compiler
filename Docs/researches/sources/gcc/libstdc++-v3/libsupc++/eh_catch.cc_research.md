# Research: sources/gcc/libstdc++-v3/libsupc++/eh_catch.cc

## Purpose
Implements catch-entry and catch-exit bookkeeping: obtaining the adjusted exception pointer, pushing and popping the caught-exception stack, and deleting completed exception objects.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_get_exception_ptr, _Unwind_Exception, __cxa_begin_catch, __cxa_eh_globals, __cxa_get_globals, __cxa_exception, _Unwind_Complete, __cxa_end_catch, and 3 more. Visible dependencies include <cstdlib>, "unwind-cxx.h".

## Control Flow
Beginning a catch fetches thread-local globals, links the caught exception onto the stack, increments handler counts, resolves adjusted pointers, and marks foreign exceptions specially. Ending a catch reverses that bookkeeping and either decrements counts, deletes completed exception objects, or preserves state across rethrow.

## Dependencies
Direct includes are <cstdlib>, "unwind-cxx.h". Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
