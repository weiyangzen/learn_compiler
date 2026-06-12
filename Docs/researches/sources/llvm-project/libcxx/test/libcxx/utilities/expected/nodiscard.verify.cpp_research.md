# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/nodiscard.verify.cpp

## Purpose
This verify test ensures important `std::expected`, `std::unexpected`, and `std::bad_expected_access` APIs are marked `[[nodiscard]]`. It checks warnings when return values from observers and monadic operations are ignored.

## Important APIs/data structures
The test covers `bad_expected_access<void>::what`, `bad_expected_access<E>::error`, `expected<T, E>` dereference, `has_value`, `value`, `error`, `value_or`, `error_or`, `and_then`, `or_else`, `transform`, `transform_error`, and `unexpected<E>::error`. It uses both `std::expected<int, int>` and `std::expected<void, int>`.

## Control flow
The `test()` function calls each API and deliberately discards the result. Each discarded expression has an `expected-warning` annotation for the nodiscard diagnostic.

## Dependencies
It includes `<expected>` and `<utility>`. The test requires at least C++23 and the Clang verify warning machinery.

## Integration points
The file is broad public-API coverage for nodiscard annotations across the expected facility. It protects both value and void specializations, monadic APIs, and error-access exception wrappers.

## Risks
Because warning text is compiler-facing, diagnostic wording changes can require updates. Adding or removing nodiscard from APIs changes the intended warning surface and should be reviewed as a public usability change.

## Test/build signals
Passing signal is verify-mode compilation where every ignored result emits the expected nodiscard warning and no unexpected warnings appear. Missing warnings indicate lost annotations.
