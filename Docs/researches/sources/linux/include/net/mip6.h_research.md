# Research: sources/linux/include/net/mip6.h

## Purpose
This header defines the IPv6 Mobility Header layout and message-type constants for Mobile IPv6.

## Important APIs and Data Structures
`struct ip6_mh` models the mobility header with next-header, header length, type, reserved field, checksum, and variable data. Constants name Binding Refresh Request, HOTI/COTI, HOT/COT, Binding Update, Binding ACK, Binding Error, and the maximum known type.

## Control Flow
IPv6 extension-header parsing can identify a mobility header, inspect `ip6mh_type`, validate the checksum/length, and dispatch by the defined message type.

## Dependencies
It depends on fixed-width kernel integer types and IPv6 extension-header users. The header itself intentionally has no external function declarations.

## Integration Points
The integration point is IPv6 input/output code that needs a shared layout for protocol 135 mobility messages.

## Risks
Risks are mostly ABI/layout related: the flexible data array follows fixed header fields, so length validation must happen in consumers before reading options.

## Test and Build Signals
Build signals are IPv6 mobility-aware code compiling against the struct and constants. Runtime signals would be correct parsing and rejection of short or unknown mobility messages.
