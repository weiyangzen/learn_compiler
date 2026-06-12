# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.primitives/iterator.basic/deprecated.verify.cpp

## Purpose
This file is a libc++ legacy iterator facade conformance test. It verifies `std::iterator` is deprecated in supported language modes.

## Important APIs/Data Structures
`std::iterator`, verify diagnostics, and deprecation attributes.
Notable API names present in the source include `std::iterator`.

## Control Flow
intentionally names `std::iterator` and expects the compile verifier to see a deprecation warning/error.
This file has no runtime `main`; its behavior is compile-time only or helper-only.

## Dependencies
Depends on standard headers: `<iterator>`.
Lit annotations: `UNSUPPORTED: c++03, c++11, c++14`.

## Integration Points
The file integrates with libc++ lit testing through its path-based standard-clause organization, `test_macros.h` feature gates, and helper headers under the libc++ test support tree. It exercises public standard-library APIs rather than project-local implementation headers.

## Risks
diagnostic wording and deprecation suppression flags are fragile.
Because this is a verify test, changed diagnostics can fail the test even when runtime behavior is unchanged.
Feature/version annotations must stay aligned with the standard mode and platform support for the exercised API.

## Test/Build Signals
This is a `compile-only` source in the libc++ test suite. It contains 0 runtime `assert` calls, 0 `LIBCPP_ASSERT` checks, and 0 `static_assert` checks in the current file.
Expected outcome is compile-time rejection under libc++ verify testing, not successful execution.
