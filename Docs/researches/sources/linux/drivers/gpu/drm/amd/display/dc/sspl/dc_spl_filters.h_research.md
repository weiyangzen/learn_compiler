# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_filters.h

## Purpose
This header declares generic SSPL filter helper functionality and the common coefficient phase count.

## Important APIs/Data Structures
- `NUM_PHASES_COEFF` is defined as 33.
- `convert_filter_s1_10_to_s1_12()` converts fixed-point coefficient arrays from S1.10 to S1.12.
- The header includes `dc_spl_types.h` for shared SSPL types and integer definitions.

## Control Flow
The header contains no executable flow. It defines the constant used by the implementation and declares the namespaced conversion function.

## Dependencies
It depends on `dc_spl_types.h` and `SPL_NAMESPACE()`. Consumers must include it when using the conversion helper.

## Integration Points
`dc_spl_filters.c` implements the declared function. Other SSPL filter-generation or programming code can include this header when converting coefficient tables.

## Risks
The phase count is part of the conversion contract; if hardware or tables use a different phase count, both buffer sizing and conversion count would be wrong. Signature changes must remain synchronized with the implementation.

## Test/Build Signals
Successful compilation of `dc_spl_filters.c` and any consumers confirms declaration consistency. Conversion tests should verify exactly `33 * num_taps` entries are processed.
