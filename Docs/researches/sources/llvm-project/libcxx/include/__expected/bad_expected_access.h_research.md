# Research: sources/llvm-project/libcxx/include/__expected/bad_expected_access.h

## Purpose
This C++23 header defines the exception thrown by `std::expected::value()` when the object contains an error.

## Important APIs/Data Structures
It declares template `bad_expected_access<E>` and specializes `bad_expected_access<void>` as the base derived from `std::exception`. The primary template stores an `_Err` object and exposes ref-qualified `error()` accessors. The `void` specialization provides `what()`, either out-of-line as a key function or inline depending on availability.

## Control Flow
All declarations are gated on `_LIBCPP_STD_VER >= 23`. Construction of the primary template moves the supplied error into storage. `what()` returns a fixed diagnostic string when no exported key function is available.

## Dependencies
It depends on libc++ config, `std::exception`, and `std::move`.

## Integration Points
`expected.h` calls `__throw_bad_expected_access` to throw this type, carrying the current error value into the exception.

## Risks
ABI availability controls whether `what()` is key-function-backed. Error storage requires a valid copy/move path at the throwing call site.

## Test/Build Signals
Tests should cover C++23 gating, `what()`, preserving error values, all `error()` value categories, and ABI availability configurations.
