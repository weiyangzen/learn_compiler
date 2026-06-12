# Research: sources/gcc/libstdc++-v3/src/c++11/ios_errcat.cc

## Purpose
This file defines the singleton error category returned by `iostream_category()`. It gives `io_errc` values a concrete `std::error_category` implementation.

## Important APIs/Data Structures
The internal `io_error_category` overrides `name()` and `message(int)`. A `constant_init` union wrapper holds the singleton category object, and `iostream_category() noexcept` returns a reference to it.

## Control Flow
`message(int)` switches on `std::io_errc` and currently recognizes `io_errc::stream`, mapping everything else to `"Unknown error"`. The singleton is constant-initialized to avoid dynamic startup ordering issues.

## Dependencies
The file forces the new string ABI, includes `<ios>`, and optionally uses a clang constant-initialization attribute. It depends on `std::error_category` and `std::string` from the iostream headers.

## Integration Points
Any code constructing `std::error_code` values from `io_errc` depends on this file. It pairs naturally with `ios_base::failure` and stream-related error reporting.

## Risks
The implementation is intentionally minimal, so unsupported enumerators collapse to a generic string. The main correctness concern is preserving singleton initialization safety and ABI visibility.

## Test/Build Signals
Tests should confirm `iostream_category().name()` and the `io_errc::stream` message string, as well as correct category identity in `error_code` comparisons. Build signals are mostly about symbol presence.
