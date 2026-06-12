# Research: sources/linux/include/linux/l2tp.h

## Purpose
`l2tp.h` is a kernel include shim for L2TP-over-IP socket support, especially L2TPv3. It pulls in address-family prerequisites and the UAPI L2TP definitions.

## Important APIs/Data Structures
This header defines no local structures or functions. Its important exported surface is the inclusion of IPv4/IPv6 address structures from `linux/in.h` and `linux/in6.h`, plus userspace-visible L2TP constants and structures from `uapi/linux/l2tp.h`.

## Control Flow
There is no executable control flow. The include guard prevents duplicate inclusion, and consumers receive the UAPI type definitions needed by kernel L2TP code.

## Dependencies
Dependencies are IPv4 socket address types, IPv6 socket address types, and the UAPI L2TP header.

## Integration Points
Kernel networking L2TP code includes this wrapper when it needs L2TP protocol definitions while remaining in the kernel include namespace. It bridges networking implementation files to ABI constants.

## Risks
The primary risk is accidental divergence from UAPI definitions if local definitions were added later. Because the file is a thin wrapper, missing include dependencies in consumers can be masked by this header.

## Test/Build Signals
Build signals are L2TP kernel configurations and networking modules that include this file. Runtime signals are L2TP tunnel/session creation tests over IPv4 and IPv6 and netlink/ioctl ABI compatibility checks.
