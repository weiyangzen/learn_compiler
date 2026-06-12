# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/layouts/class_mandate_neg.cc

## Purpose
Negative compile coverage for layout mapping mandates across the standard layouts.

## Important APIs/Data Structures
Uses helper templates that instantiate invalid `Layout::mapping<Extents>` objects and invalid mapping-to-mapping conversions where extents or index-type representability breaks.

## Control Flow
Namespace-scope objects and immediately evaluated function calls force the invalid constructors to instantiate without any runtime harness.

## Dependencies
System/library headers: <cstdint>.

## Integration Points
It is the mapping-level analogue of the extents and mdspan mandate tests, catching bad layout instantiations before richer indexing or subview tests execute.

## Risks
The file is focused on representability and conversion constraints, not on every mapping precondition exposed by the standard.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++23 } }; { dg-prune-output "must be representable as index_type" }; { dg-prune-output "static assertion failed" }
