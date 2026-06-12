# Research: sources/llvm-project/libcxx/test/std/utilities/meta/meta.rel/is_invocable_r.compile.pass.cpp

## Purpose
compile-only regression coverage for `std::is_invocable_r` with non-movable return objects and return-type formation.

## Important APIs/Data Structures
- standard APIs under test: `is_copy_constructible_v`, `is_invocable_r`, `is_move_constructible_v`
- local fixtures/data structures: `CantMove`, `form`
- compile-time assertions: `39` `static_assert` occurrence(s)

## Control Flow
Static assertions form function types returning `CantMove` and verify that the trait models invocability without requiring copy/move construction of the result.

## Dependencies
- headers: `type_traits`
- lit annotations: UNSUPPORTED: c++03, c++11, c++14
- test harness helpers: none visible in this file

## Integration Points
- Runs as a libc++ lit test under `libcxx/test/std/utilities/meta`, mapping directly to the C++ standard type-traits subclauses.
- The `.compile.pass` suffix means successful compilation is the signal; no runtime behavior is required.

## Risks
Standard-version and platform annotations must stay aligned with trait availability and compiler support.

## Test/Build Signals
- lit directives: UNSUPPORTED: c++03, c++11, c++14
- build signal is compile-time checking through `39` static assertions plus any `ASSERT_SAME_TYPE`/diagnostic expectations.
- there is no runtime `main`; the compile or verify phase is the only signal.
