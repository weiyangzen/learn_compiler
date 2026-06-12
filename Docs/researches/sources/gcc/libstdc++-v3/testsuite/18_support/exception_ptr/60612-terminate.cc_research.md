# Research: sources/gcc/libstdc++-v3/testsuite/18_support/exception_ptr/60612-terminate.cc

## Purpose
This runtime regression test checks `noexcept`-triggered termination interaction with exception support for PR libstdc++/60612.

## Important APIs/Data Structures
Important APIs are `std::set_terminate`, the custom `terminate()` handler, and `f() noexcept`, which triggers termination when it throws.

## Control Flow
The test installs a terminate handler that exits with success, then calls the `noexcept` function in environments where the relevant C99 stdlib support is enabled.

## Dependencies
Dependencies are `<exception>`, `<stdlib.h>`, and the `_GLIBCXX_USE_C99_STDLIB` feature path.

## Integration Points
It checks the runtime’s termination path when exception_ptr-related support coexists with `noexcept` semantics.

## Risks
Termination-path tests are intentionally one-shot and environment-gated.

## Test/Build Signals
Runtime signal: // { dg-do run { target c++11 } }.
