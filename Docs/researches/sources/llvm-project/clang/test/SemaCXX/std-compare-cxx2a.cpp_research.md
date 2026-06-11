# Research: sources/llvm-project/clang/test/SemaCXX/std-compare-cxx2a.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/std-compare-cxx2a.cpp`
Purpose: diagnostics-only test for malformed or missing `<compare>` support types used by the spaceship operator. Important symbols: staged fake `std::partial_ordering` / `std::strong_ordering` definitions, `compare_not_found_test`, `deduction_compare_not_found`, `default_compare_not_found`, and `TEST_TRIVIAL` alternate path. Dependencies/integration: explicitly relies on built-in `<=>` lowering requiring specific standard-library shapes; validates messages when the library type is missing, incomplete, missing members, non-constexpr, or non-trivially-copyable. Risks/study notes: shows that spaceship support is partly ABI/library-shape sensitive, not just parser support.
