# Research: sources/llvm-project/libcxxabi/test/catch_array_01.pass.cpp

## Purpose

This test checks that an array expression thrown as an exception decays to a pointer and is not caught by an array reference handler. It covers exception handler matching for array-to-pointer conversion and a known GCC divergence.

## Important APIs and Data Structures

The central type is `typedef char Array[4]`. The test throws an `Array` object and then tries handlers for `Array&` and `...`. Assertions from `<cassert>` encode the expected matching behavior.

## Control Flow

`main` creates a small character array, throws it, and expects the throw expression to produce a `char*` exception object. The `catch (Array& b)` block must not match; if it does, the test fails. The catch-all is the only successful handler.

## Dependencies

The test depends on C++ exception support and compiler/runtime agreement on array decay in throw expressions. It is marked `XFAIL: gcc` because GCC incorrectly accepts this catch-by-reference case.

## Integration Points

The test feeds the libcxxabi exception matching path, especially type information comparison for array references versus pointer exception objects. It complements the companion array-by-value test.

## Risks

Handler matching here is subtle because array parameter syntax in other contexts can adjust to pointer types. Treating `Array&` as equivalent to `char*` would incorrectly catch the exception.

## Test and Build Signals

Lit disables it under `no-exceptions` and expects GCC failure. A passing libcxxabi run skips the `Array&` handler and exits through `catch (...)` with status zero.
