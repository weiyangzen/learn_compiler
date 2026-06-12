# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/span/at.cc

## Purpose
This run-time c++26 test targets `span`. Checks the C++26 `std::span::at` bounds-checked accessor, including successful reads and `std::out_of_range` on invalid indices. It is structured as a libstdc++ testsuite case rather than production code, so the value is in the assertions and diagnostics it locks down.

## Important APIs/Data Structures
The primary subject is `std::span` from `<span>` or closely related standard headers. Key APIs exercised are `subspan` slicing, bounds-checked access, and runtime `VERIFY` assertions. Testsuite-specific scaffolding comes from `testsuite_hooks.h`.

## Control Flow
The file relies on top-level declarations and compile-time checks without a meaningful runtime control path. Runtime validation is assertion-heavy, with 5 `VERIFY` checks guarding expected states and values. Exception paths are exercised explicitly through 2 `try`/`catch` blocks.

## Dependencies
Standard-library dependencies are `<span>`, and `<stdexcept>`. Testsuite dependencies are `testsuite_hooks.h`. Build orchestration is controlled by DejaGnu directives: `dg-do run { target c++26 }`.

## Integration Points
This file integrates with the libstdc++ testsuite harness for `span` and validates observable behavior through either `VERIFY`, `static_assert`, or expected diagnostics.

## Risks
The main regression risk is that a future libstdc++ change could preserve the surface API of `span` while subtly changing constructor selection, ordering, iterator safety, or exception behavior. Because many checks are example-based, edge cases outside the concrete values used here can still escape unless covered by neighboring tests.

## Test/Build Signals
DejaGnu treats this as a run-time case in c++26. The file contains 5 `VERIFY` checks, 0 `static_assert` checks, 2 expected warning markers, and 0 expected error markers. Debug mode required: no. Expected failure: no.
