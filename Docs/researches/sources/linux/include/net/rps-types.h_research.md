# Research: sources/linux/include/net/rps-types.h

## Purpose
Defines the packed RPS tag pointer type and helpers that decode table pointer, mask, and log size from it.

## Important APIs/Data Structures
`rps_tag_ptr`, `rps_tag_to_log`, `rps_tag_to_mask`, and `rps_tag_to_table`.

Source inventory: 0 structs, 0 enums, 0 callback typedefs, 0 macros, and 3 function declarations or inline helpers. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: none found in this header. Representative functions/helpers: `rps_tag_to_log`, `rps_tag_to_mask`, `rps_tag_to_table`.

## Control Flow
RPS code stores a table pointer with low-bit metadata, then masks/shifts the tag to recover the flow-table pointer and size parameters.

## Dependencies
The header has no direct `#include` dependencies beyond its guard. Its include guard is `_NET_RPS_TYPES_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by `rps.h` and receive packet steering flow-table logic.

## Risks
Pointer tagging relies on alignment and exact low-bit layout. Incorrect masks can create invalid table pointers or wrong CPU-selection masks.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/rps-types.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
