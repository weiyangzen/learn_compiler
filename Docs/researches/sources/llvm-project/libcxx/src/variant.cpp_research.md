# Research: sources/llvm-project/libcxx/src/variant.cpp

## Purpose
Defines the out-of-line diagnostic string for `std::bad_variant_access`.

## Important APIs/Data Structures
The only implemented API is `const char* bad_variant_access::what() const noexcept`, returning a string literal.

## Control Flow
There is no branching; every instance returns `bad_variant_access`.

## Dependencies
Depends on `<variant>`.

## Integration Points
Used by `std::variant` operations that throw `bad_variant_access`, such as invalid `get` and `visit` paths declared in headers.

## Risks
ABI stability of the out-of-line symbol and exact `what()` string expectations are the main risks.

## Test/Build Signals
Signals include variant exception tests, no-exceptions header throw behavior, and ABI symbol checks.
