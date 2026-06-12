# Research: sources/llvm-project/libcxx/include/__mdspan/layout_stride.h

## Purpose
Implements `layout_stride::mapping`, the general strided mdspan layout policy.

## Important APIs/Data Structures
Defines mapping aliases, constructors from extents plus span/array strides, converting constructor from other unique strided mappings, `strides`, `required_span_size`, `operator()`, layout property predicates, `stride`, and equality.

## Control Flow
Constructors validate positive strides, representable required span size, uniqueness via stride ordering, and zero base offset when converting. Offset calculation sums `index * stride` terms. Exhaustiveness is determined by comparing sorted stride coverage against extents.

## Dependencies
Uses `extents`, mapping concepts, `addressof`, type traits, `as_const`, integer sequences, `swap`, `array`, `limits`, `span`, and assertions.

## Integration Points
Acts as the interoperability mapping for arbitrary strided views and conversions from `layout_left`/`layout_right` mappings.

## Risks
Stride validation is subtle: equal strides are valid only with singleton/zero extents, and required-span overflow must be caught. Conversion from arbitrary mappings must reject nonzero base offsets.

## Test/Build Signals
Tests should cover custom strides, non-unique rejection, exhaustive vs non-exhaustive layouts, conversions from left/right/stride, rank zero, zero extents, and overflow assertions.
