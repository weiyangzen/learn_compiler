# Research: sources/linux/include/net/psp.h

## Purpose
Umbrella include for PSP networking support that pulls in the PSP public types and helper functions.

## Important APIs/Data Structures
Re-exports declarations from `<net/psp/types.h>` and `<net/psp/functions.h>` under a single include guard.

Source inventory: 0 structs, 0 enums, 0 callback typedefs, 0 macros, and 0 function declarations or inline helpers. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: none found in this header. Representative functions/helpers: none found in this header.

## Control Flow
No independent runtime flow; including this header makes PSP header formats, device/association structures, and inline socket/SKB helpers visible together.

## Dependencies
The header includes `<uapi/linux/psp.h>`, `<net/psp/functions.h>`, `<net/psp/types.h>`. Its include guard is `__NET_PSP_ALL_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by code that needs the complete PSP interface rather than just types or helpers.

## Risks
Because it aggregates PSP interfaces, include-order changes can hide required declarations or expose optional stubs differently under PSP configs.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/psp.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
