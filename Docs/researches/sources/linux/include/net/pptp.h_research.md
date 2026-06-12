# Research: sources/linux/include/net/pptp.h

## Purpose
Defines PPTP GRE header layout and constants used by PPTP over PPP/GRE handling.

## Important APIs/Data Structures
`struct pptp_gre_header`, PPP LCP echo constants, `MISSING_WINDOW`, `WRAPPED`, and `PPTP_HEADER_OVERHEAD`.

Source inventory: 2 structs, 0 enums, 0 callback typedefs, 6 macros, and 0 function declarations or inline helpers. Representative structs: `pptp_gre_header`, `gre_base_hdr`. Representative enums: none found in this header. Representative macros: `PPP_LCP_ECHOREQ`, `PPP_LCP_ECHOREP`, `SC_RCV_BITS`, `MISSING_WINDOW`, `WRAPPED`, `PPTP_HEADER_OVERHEAD`. Representative functions/helpers: none found in this header.

## Control Flow
Implementation code uses the GRE header fields to track sequence/acknowledgment numbers and applies the wrapping macro for 32-bit sequence comparisons.

## Dependencies
The header includes `<linux/types.h>`, `<net/gre.h>`. Its include guard is `_NET_PPTP_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by PPTP tunnel code and PPP/GRE packet formatting/parsing paths.

## Risks
The wraparound comparison and packed network header fields must stay exact; mistakes can drop valid reordered packets or accept stale sequence numbers.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/pptp.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
