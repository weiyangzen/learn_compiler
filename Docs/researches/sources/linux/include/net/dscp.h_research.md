# Research: sources/linux/include/net/dscp.h

## Purpose
`dscp.h` defines named Differentiated Services Code Point constants and documents DSCP pool allocation classes.

## Important APIs/data structures
It provides macros for standardized DSCP values such as `DSCP_CS0` through `DSCP_CS7`, `DSCP_AFxx`, `DSCP_EF`, `DSCP_VOICE_ADMIT`, `DSCP_LE`, and `DSCP_MAX`.

## Control flow
There is no runtime control flow. Callers include the header to use symbolic DSCP values when classifying or marking traffic.

## Dependencies
The header is standalone except for normal preprocessor inclusion.

## Integration points
It integrates with QoS, DCB, traffic control, packet marking, and DS-field manipulation code that needs stable symbolic names for DSCP codepoints.

## Risks
The values must match IANA/RFC assignments. `DSCP_DF` aliases `DSCP_CS0`, so code should avoid assuming distinct values.

## Test/build signals
Build signals are simple include users. Validation is mostly compile-time and review-based: consumers should shift DSCP into the IPv4/IPv6 DS field correctly and respect `DSCP_MAX` as 64 codepoints.
