# Research: sources/linux/include/net/inet_dscp.h

## Purpose
Defines a type-safe representation and helpers for Differentiated Services Code Point values in INET code.

## Important APIs/Data Structures
`dscp_t` is a bitwise `u8` type representing the DS field with ECN/CU bits cleared. `INET_DSCP_MASK` selects DSCP bits, and `INET_DSCP_LEGACY_TOS_MASK` supports older IPv4 precedence-compatible behavior. Helpers convert DS fields to `dscp_t`, convert back to DS field representation, and validate that a byte contains only DSCP bits.

## Control Flow
Callers receiving a TOS/Traffic Class byte call `inet_dsfield_to_dscp()` to strip ECN bits before route or policy use. Callers emitting a stored DSCP call `inet_dscp_to_dsfield()`.

## Dependencies
Depends only on Linux integer types.

## Integration Points
Used by flow keys, sockets, IPv4 output, route lookup, and policy routing code where DSCP must not be polluted by ECN bits.

## Risks
The stored value is not right-shifted to a 0-63 codepoint; it remains in DS-field bit position. Treating `dscp_t` as a raw priority number would be wrong. Bitwise typing helps catch mistakes but can be bypassed with force casts.

## Test/Build Signals
Signals include sparse/type checking, DSCP route lookup tests that vary ECN bits, validation rejection for low-bit values, and TOS/Traffic Class socket option behavior.
