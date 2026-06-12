# Research: sources/linux/include/linux/ioam6_iptunnel.h

## Purpose
This header wraps the IPv6 IOAM lightweight tunnel UAPI definitions for kernel inclusion. It gives kernel tunnel code a `linux/` include path while preserving UAPI ownership of the actual interface.

## Important APIs/Data Structures
The header only includes `<uapi/linux/ioam6_iptunnel.h>` under the `_LINUX_IOAM6_IPTUNNEL_H` guard. It defines no additional APIs or structures.

## Control Flow
There is no runtime behavior. Its role is preprocessing exposure of IOAM6 tunnel UAPI definitions.

## Dependencies
The only dependency is the IOAM6 lightweight tunnel UAPI header.

## Integration Points
IPv6 lightweight tunnel and IOAM encapsulation code can include this wrapper to use the same structures and constants that define the user/kernel tunnel API.

## Risks
The wrapper does not shield kernel code from UAPI changes. Behavioral compatibility must be maintained in the code consuming the UAPI definitions.

## Test/Build Signals
Successful compilation of IOAM6 tunnel code is the immediate signal. Runtime validation should exercise tunnel setup, attribute parsing, and packet handling paths that use the included UAPI values.
