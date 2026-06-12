# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/layouts/debug/out_of_bounds_neg.cc

## Purpose
Debug-mode negative test for out-of-bounds mapping calls.

## Important APIs/Data Structures
Targets `operator()` on `layout_left`, `layout_right`, and `layout_stride` mappings with coordinates outside one-dimensional and three-dimensional extents.

## Control Flow
Two constexpr helpers perform invalid indexing and are instantiated under `static_assert` for each layout so the debug assertion path is exercised during compilation.

## Dependencies
Header-only helper with no direct includes in this file; it relies on the including translation units and the libstdc++ testsuite environment.

## Integration Points
It gives debug configurations their own focused signal that bounds checking is wired into mapping access, not only into higher-level mdspan wrappers.

## Risks
The file depends on debug-mode availability and diagnostic shape, so it is inherently more configuration-sensitive than the ordinary run tests.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++23 } }; { dg-require-debug-mode "" }; { dg-prune-output "non-constant condition for static assertion" }; { dg-prune-output "__glibcxx_assert" }
