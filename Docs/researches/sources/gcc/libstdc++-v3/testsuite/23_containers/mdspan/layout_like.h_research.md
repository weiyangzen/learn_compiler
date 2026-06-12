# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/layout_like.h

## Purpose
Provides a minimal custom layout/mapping type for concept and integration tests that should not depend on the standard layouts.

## Important APIs/Data Structures
The key API is `CustomLayout<Noexcept>::mapping<Extents>`, which exposes the standard mapping typedefs, `extents`, `required_span_size`, `operator()`, `stride`, and uniqueness/strided/exhaustive queries.

## Control Flow
There is no executable driver here; the mapping stores extents, returns a degenerate index mapping, and intentionally keeps semantics simple so consuming tests can focus on constraints and exception specifications.

## Dependencies
Header-only helper with no direct includes in this file; it relies on the including translation units and the libstdc++ testsuite environment.

## Integration Points
It lets the testsuite ask whether mdspan accepts a mapping-like object at all, independent of the arithmetic complexity of `layout_left`, `layout_right`, or `layout_stride`.

## Risks
Because every index maps to zero, it is only suitable for API-shape and constraint tests, not for realistic layout arithmetic coverage.

## Test/Build Signals
Header-only helper with no standalone dg directives; the signal is successful inclusion and the downstream behavior of the translation units that use it.
