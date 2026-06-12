# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/layouts/padded.cc

## Purpose
Positive conformance suite for `layout_left_padded` and `layout_right_padded`.

## Important APIs/Data Structures
Exercises padded-layout default construction, construction from extents and other mappings, conversions to and from unpadded layouts, stride and exhaustiveness behavior, equality, and required-span-size edge cases.

## Control Flow
The file is organized as helper groups for representability, constructors, conversions, stride checks, exhaustiveness, equality, and overflow-sensitive required-span-size behavior, then runs the full matrix for both padded layout families.

## Dependencies
System/library headers: <mdspan>, <cstdint>, <testsuite_hooks.h>. Local test helpers: "../int_like.h", "../layout_traits.h".

## Integration Points
It is the positive counterpart to `padded_neg.cc` and also feeds assumptions used by `submdspan_mapping.cc` when slices preserve padded layouts.

## Risks
Padded layouts mix side-awareness, representability, and runtime/static padding values, so regressions here can be subtle and cross-cutting.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++26 } }
