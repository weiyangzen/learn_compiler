# Research: sources/llvm-project/libcxx/test/std/ranges/range.access/begin.verify.cpp

## Purpose
- This file is a libc++ C++20 ranges access customization point test for `std::ranges::begin/std::ranges::cbegin`, focused on diagnostics for ranges::begin on non-borrowed rvalues. It is C++20-only, matching the availability of ranges CPOs or concepts under test. The file is a negative compile test that intentionally expects diagnostics rather than a successful run.

## Important APIs/Data Structures
- Primary API under test: `std::ranges::begin/std::ranges::cbegin`.
- Important standard-library names used directly include `std::ranges::begin`, `std::ranges::enable_borrowed_range`, `std::ranges::`.
- Local helper types/data structures include `NonBorrowedRange`, used to model accepted and rejected API shapes.
- Header surface exercised by this file includes `<ranges>`.

## Control Flow
- Execution is organized around `test`, with `main` invoking the concrete cases when this is a run test.
- The interesting path is compile-time: invalid forms are instantiated next to `expected-error` annotations so lit verifies the mandated diagnostic behavior.
- Observable checks in this file include 1 compile-time assertion checks, 2 expected diagnostic annotations.

## Dependencies
- Direct includes are `<ranges>`.
- Negative-test behavior depends on clang/libc++ lit verification of `expected-error` comments.

## Integration Points
- Integrates `<ranges>` CPO dispatch rules with array handling, member lookup, ADL lookup, borrowed-range filtering, iterator concepts, and header availability.
- Standard-version annotations ensure the file only participates when the language mode exposes the tested API surface.

## Risks
- Expected diagnostic text can become stale when constraints are refactored, so failures may indicate wording drift rather than runtime behavior.
- Ranges CPO tests are sensitive to lookup-order changes, borrowed-range rules, incomplete-type SFINAE, and iterator concept conformance details.

## Test/Build Signals
- Lit classification: `negative compile/verify test` based on the filename suffix.
- Lit/configuration directives present: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- The file contains 2 `expected-error` annotation(s), so success means the compiler produced the intended diagnostics.
