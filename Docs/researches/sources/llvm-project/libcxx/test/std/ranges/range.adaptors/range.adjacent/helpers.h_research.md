# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.adjacent/helpers.h

## Purpose
Provides hand-written expected tuple aliases for adjacent-view dereference and member-type tests.

## Important APIs/Data Structures
`ExpectedTupleType<N,T>` specializations for N=1..5 and `expectedTupleType<N,T>` alias.

Local scaffolding observed in this file includes: compile-time constraints and `main` assertions. Header dependencies include <tuple>.

## Control Flow
Header-only helper with no executable control flow. Including tests instantiate the alias to compare returned tuples against exact reference/value types. This is a header-style or compile-only file with no runtime `main` body.

## Dependencies
Depends on `<ranges>`, tuple/array/assert/type-trait support, this directory's `helpers.h`, and shared libc++ range adaptor fixtures from `../range_adaptor_types.h` or `../../range_adaptor_types.h` where the test needs custom view categories.

## Integration Points
Part of the libc++ C++23 `adjacent_view` test matrix. It integrates with shared range adaptor test fixtures and verifies behavior expected by pipelines using `views::adjacent`.

## Risks
The helper only covers arities 1 through 5 by design; new arities need explicit specializations to preserve the independent-oracle style.

## Test/Build Signals
Header helper; no lit directive beyond include guards. Build signal is successful inclusion and template instantiation by dependent tests.
