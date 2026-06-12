# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/span/front_neg.cc

## Purpose
This compile-only c++20 test targets `span`. Negative test that ensures `std::span` rejects invalid construction or out-of-bounds element/slicing operations. It is structured as a libstdc++ testsuite case rather than production code, so the value is in the assertions and diagnostics it locks down.

## Important APIs/Data Structures
The primary subject is `std::span` from `<span>` or closely related standard headers. Key APIs exercised are `front` access, and compile-time assertions. Supporting standard headers include `span`.

## Control Flow
The file relies on top-level declarations and compile-time checks without a meaningful runtime control path. Compile-time conformance is reinforced by 2 `static_assert` expressions. Observable container state is checked by reading adapter accessors and then consuming elements to verify ordering semantics.

## Dependencies
Standard-library dependencies are `<span>`. Build orchestration is controlled by DejaGnu directives: `dg-do compile { target c++20 }`, `dg-error "assert_fail" "" { target *-*-* } 0`, and `dg-prune-output "called in a constant expression"`.

## Integration Points
This file integrates with the libstdc++ testsuite harness for `span` and validates observable behavior through either `VERIFY`, `static_assert`, or expected diagnostics.

## Risks
The main regression risk is that a future libstdc++ change could preserve the surface API of `span` while subtly changing constructor selection, ordering, iterator safety, or exception behavior. Compile-time-only coverage will not catch runtime issues such as incorrect heap ordering, invalidation, or allocator state transfer. Negative tests are especially sensitive to wording, debug-mode configuration, and whether failures happen at compile time, runtime abort, or warning emission.

## Test/Build Signals
DejaGnu treats this as a compile-only case in c++20. The file contains 0 `VERIFY` checks, 2 `static_assert` checks, 0 expected warning markers, and 2 expected error markers. Debug mode required: no. Expected failure: no.
