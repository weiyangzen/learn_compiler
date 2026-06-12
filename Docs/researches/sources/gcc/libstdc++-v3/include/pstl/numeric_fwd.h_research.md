# Research: sources/gcc/libstdc++-v3/include/pstl/numeric_fwd.h

## Purpose
This header forward-declares the internal PSTL numeric brick and pattern interfaces. It separates algorithm interface structure from the heavier implementation in `numeric_impl.h`.

## Important APIs/data structures
- Declarations for `__brick_transform_reduce` in binary/binary and unary/binary forms.
- Declarations for `__pattern_transform_reduce`, including parallel-tag specializations.
- Declarations for `__brick_transform_scan` and `__pattern_transform_scan`, with floating-point and non-floating-point parallel variants.
- Declarations for `__brick_adjacent_difference` and `__pattern_adjacent_difference`.

## Control flow
- There is no runtime behavior here; the file defines the internal function taxonomy.
- Tag-based overload structure is explicit: generic `_Tag` overloads, `__parallel_tag<_IsVector>` overloads, and `std::true_type`/`std::false_type` vectorization markers.
- Scan declarations already encode an important semantic split between floating-point and non-floating-point parallel scan behavior.

## Dependencies
- Includes `<type_traits>` and `<utility>`.
- Relies on internal PSTL tag types such as `__parallel_tag`, which are not defined in this file.
- Uses `std::pair` and `std::enable_if` in forward-declared signatures.

## Integration points
- Acts as the contract between public glue headers and the internal numeric implementation.
- Allows other PSTL headers, notably `glue_algorithm_impl.h` and `glue_numeric_impl.h`, to depend on numeric pattern signatures without including the full implementation body.
- Encodes backend-specialization hooks used later by `parallel_backend.h` consumers.

## Risks
- Forward declarations must stay perfectly synchronized with definitions in `numeric_impl.h`; drift would cause hard template errors.
- The file exposes a fairly intricate overload lattice, making maintenance sensitive to subtle signature changes.
- Floating-point special handling is only declared here, so incorrect assumptions by callers could hide determinism issues until instantiation.

## Test/build signals
- This file is mainly a parse-time contract check.
- Instantiation coverage should verify that all declared overload families have matching definitions reachable through includes.
- The presence of both generic-tag and parallel-tag declarations signals deliberate support for serial, vector, and parallel numeric execution paths.
