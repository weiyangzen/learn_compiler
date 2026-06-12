# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.zip/borrowing.compile.pass.cpp

## Purpose
This file covers borrowed-range propagation for `zip_view` for libc++'s `zip_view` implementation, whose broader role is zipping several ranges into tuple-like element references. It uses compile-time checks to confirm whether the adaptor preserves `borrowed_range` when the base ranges allow it.

## Important APIs/Data Structures
Primary standard surface: `zip_view` and `std::views::zip`. Referenced APIs and helper data structures include `view_base`, `enable_borrowed_range`, `borrowed_range`, `zip_view`, `Borrowed`, `NonBorrowed`. Local declarations in the file include structs/classes `Borrowed`, `NonBorrowed`, concepts none, aliases none, and functions none.

## Control Flow
The file is compile-only: the important flow is template substitution through `static_assert` and constrained declarations; successful compilation is the pass condition.

## Dependencies
Standard headers: `<ranges>`. Local libc++ test support: none recorded.

## Integration Points
Runs as a libc++ lit conformance test for `zip_view` and its `std::views::zip` entry point, integrating the standard `<ranges>` implementation with libc++ test iterator/range fixtures.

## Risks
Concept regressions affect generic code because an implementation may accidentally promise stronger traversal, const, sized, common, or borrowed-range properties than it can deliver.

## Test/Build Signals
Lit/build signals: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20. The source has 38 lines and 7 total assertion/check macro sites, including 7 `static_assert` sites and 0 runtime/assertion-macro sites. It is a compile-only conformance test.
