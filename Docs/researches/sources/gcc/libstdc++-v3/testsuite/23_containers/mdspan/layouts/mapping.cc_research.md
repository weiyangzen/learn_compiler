# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/layouts/mapping.cc

## Purpose
Main conformance test for mapping behavior across standard and padded layout families.

## Important APIs/Data Structures
Covers mapping traits, `operator()`, `required_span_size`, stride queries, equality, `operator==` availability, and padded-layout comparability; it also reuses the custom integer-like types from `int_like.h`.

## Control Flow
The file first proves mapping class properties and concepts, then derives expected linear indices from strides, checks span-size arithmetic, and finally explores equality and cross-layout comparison behavior.

## Dependencies
System/library headers: <mdspan>, <cstdint>, <testsuite_hooks.h>. Local test helpers: "../int_like.h", "../layout_traits.h".

## Integration Points
Most later mdspan and submdspan tests assume the arithmetic and trait answers validated here, so this file is a core dependency for the rest of the subset.

## Risks
Its breadth makes it valuable as a regression net, but failures can originate in many independent helper sections and are not always localized by one assertion.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++23 } }
