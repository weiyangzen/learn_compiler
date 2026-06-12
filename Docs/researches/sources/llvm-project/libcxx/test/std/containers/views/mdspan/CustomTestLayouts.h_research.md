# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/CustomTestLayouts.h

## Purpose
Defines custom mdspan layout/mapping test doubles used to exercise mapping conversion, comparison, representability, uniqueness, exhaustiveness, stridedness, and swapping behavior.

## Important APIs/Data Structures
Provides layout and mapping wrappers such as `layout_wrapping_integral`, `always_convertible_layout`, `layout_strided_like`, mapping observer APIs, property queries, `required_span_size`, `stride`, and `swap`.

## Control Flow
The header declares mapping templates with mdspan-compatible nested aliases and observers. Downstream tests instantiate them as source or comparison mappings for standard layout constructors and equality operators.

## Dependencies
Includes `algorithm`, `array`, `cassert`, `cinttypes`, `concepts`, `cstddef`, `limits`, `mdspan`, `type_traits`, `utility`.

## Integration Points
These headers are local mdspan test infrastructure under `std/containers/views/mdspan` and are consumed by the listed accessor, extents, and layout tests rather than built as standalone programs.

## Risks
Because these are test doubles for standard layout contracts, their nested types and property functions must stay aligned with mdspan mapping requirements; over-simplifying them can hide conversion or comparison regressions.

## Test/Build Signals
Header-only support file with `no explicit lit feature restriction in this file`; 0 assertion-like checks in the header itself; exported helper names observed: `not_extents_constructible_tag`, `layout_wrapping_integral`, `required_span_size_is_representable`, `is_always_unique`, `is_always_exhaustive`, `is_always_strided`, `is_unique`, `is_exhaustive`, `is_strided`, `swap`, `construct_mapping`, `always_convertible_layout`. Its build signal is successful inclusion and instantiation by the dependent mdspan tests.
