# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/span/nodiscard.cc

## Purpose
This compile-only c++20 test targets `span`. Verifies that selected `std::span` APIs preserve their intended `[[nodiscard]]` diagnostics. It is structured as a libstdc++ testsuite case rather than production code, so the value is in the assertions and diagnostics it locks down.

## Important APIs/Data Structures
The primary subject is `std::span` from `<span>` or closely related standard headers. Local helper types and aliases include `S`. Key APIs exercised are `subspan` slicing, `first` slicing, `last` slicing, `front` access, `back` access, `as_bytes` view conversion, and 1 more. Supporting standard headers include `span`.

## Control Flow
The file relies on top-level declarations and compile-time checks without a meaningful runtime control path. Observable container state is checked by reading adapter accessors and then consuming elements to verify ordering semantics.

## Dependencies
Standard-library dependencies are `<span>`. Build orchestration is controlled by DejaGnu directives: `dg-do compile { target c++20 }`.

## Integration Points
This file integrates with the libstdc++ testsuite harness for `span` and validates observable behavior through either `VERIFY`, `static_assert`, or expected diagnostics.

## Risks
The main regression risk is that a future libstdc++ change could preserve the surface API of `span` while subtly changing constructor selection, ordering, iterator safety, or exception behavior.

## Test/Build Signals
DejaGnu treats this as a compile-only case in c++20. The file contains 0 `VERIFY` checks, 0 `static_assert` checks, 25 expected warning markers, and 0 expected error markers. Debug mode required: no. Expected failure: no.
