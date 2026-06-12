# Research: sources/linux/net/ipv6/ip6_offload.h

## Purpose
`ip6_offload.h` declares internal IPv6 offload initialization and teardown helpers used by IPv6 GSO/GRO support.

## Important APIs/Data Structures
The header declares `ipv6_exthdrs_offload_init()`, `udpv6_offload_init()`, `udpv6_offload_exit()`, and `tcpv6_offload_init()`. It does not define data structures.

## Control Flow
There is no runtime control flow in the header. Including C files call these functions during IPv6 offload setup or teardown.

## Dependencies
The header is guarded by `__ip6_offload_h` and is intended for IPv6 networking implementation files. Function definitions are provided in other IPv6 offload source units.

## Integration Points
`ip6_offload.c` includes this header and calls `tcpv6_offload_init()` and `ipv6_exthdrs_offload_init()` during `ipv6_offload_init()`. UDPv6 offload users include the UDPv6 offload implementation.

## Risks
The header is small, so the main risk is declaration drift from implementation signatures. Because these are init/exit hooks, missing declarations or wrong prototypes fail at build time.

## Test/Build Signals
The relevant signal is successful compilation and linkage of IPv6 offload units that include this header, especially configurations with TCPv6, UDPv6, and extension-header offloads.
