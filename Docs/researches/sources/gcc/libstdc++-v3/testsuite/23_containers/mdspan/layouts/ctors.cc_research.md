# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/layouts/ctors.cc

## Purpose
Comprehensive constructor coverage for `layout_left`, `layout_right`, and padded mappings.

## Important APIs/Data Structures
Exercises default construction, construction from extents, same-layout conversions, opposite-layout conversions, rank-zero special cases, `layout_stride` conversions, and mapping deduction.

## Control Flow
The file is partitioned into namespaces such as `default_ctor`, `from_extents`, `from_same_layout`, `from_left_or_right`, `from_rank0`, and `from_stride`, with `main` dispatching each group for the supported layout families.

## Dependencies
System/library headers: <mdspan>, <cstdint>, <testsuite_hooks.h>. Local test helpers: "../layout_traits.h".

## Integration Points
It is the central constructor suite for mappings and feeds many assumptions used later by mapping arithmetic and submdspan return-type tests.

## Risks
Because it mixes implicit-vs-explicit conversion policy with representability and stride preservation, even small spec changes can affect many assertions here.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++23 } }
