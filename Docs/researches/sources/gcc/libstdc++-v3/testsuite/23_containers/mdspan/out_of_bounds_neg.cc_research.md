# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/out_of_bounds_neg.cc

## Purpose
Negative compile test for out-of-bounds `mdspan` indexing with multi-index syntax.

## Important APIs/Data Structures
Builds mdspans from several layout families, including the local layout-like helper, and indexes them with a coordinate tuple that exceeds the declared extents.

## Control Flow
A single constexpr helper performs the bad access and is instantiated under `static_assert` for each layout so the failure happens during constant evaluation.

## Dependencies
Local test helpers: "layout_like.h".

## Integration Points
This is the mdspan-level counterpart to the raw-mapping debug bounds tests and proves the wrapper does not bypass index validation.

## Risks
It covers only one representative bad coordinate pattern per layout family, so it should be read as a sentinel rather than an exhaustive bounds matrix.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++23 } }; { dg-prune-output "non-constant condition" }; { dg-prune-output "__glibcxx_assert" }
