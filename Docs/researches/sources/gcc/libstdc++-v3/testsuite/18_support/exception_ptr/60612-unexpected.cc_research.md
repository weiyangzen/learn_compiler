# Research: sources/gcc/libstdc++-v3/testsuite/18_support/exception_ptr/60612-unexpected.cc

## Purpose
This runtime regression test checks the legacy `throw()`/unexpected termination path related to PR libstdc++/60612.

## Important APIs/Data Structures
Important APIs are `std::set_unexpected`, the custom `unexpected()` handler, and `f() throw()`.

## Control Flow
The test installs the unexpected handler and calls the throwing `throw()` function on applicable language modes. The handler exits successfully, making the expected path observable.

## Dependencies
Dependencies are deprecated exception-spec support, `<exception>`, and `<stdlib.h>`.

## Integration Points
It covers backward-compatibility behavior in the exception runtime for legacy exception specifications.

## Risks
Legacy-only path and warning-suppressed by necessity.

## Test/Build Signals
Runtime signal: // { dg-options "-Wno-deprecated-declarations" }; // { dg-do run { target { c++11_only || c++14_only } } }.
