# Research: sources/linux/include/net/rose.h

## Purpose
Provides the ROSE address length constant used by the ROSE packet radio protocol stack.

## Important APIs/Data Structures
`ROSE_ADDR_LEN`.

Source inventory: 0 structs, 0 enums, 0 callback typedefs, 1 macros, and 0 function declarations or inline helpers. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: `ROSE_ADDR_LEN`. Representative functions/helpers: none found in this header.

## Control Flow
No control flow is defined; implementations use the constant when sizing, parsing, or copying ROSE addresses.

## Dependencies
The header has no direct `#include` dependencies beyond its guard. Its include guard is `_ROSE_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by ROSE protocol address structures and packet parsing code.

## Risks
Changing the length would break the fixed address format used on the wire and in socket address handling.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/rose.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
