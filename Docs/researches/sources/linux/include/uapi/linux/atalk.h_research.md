# Research: sources/linux/include/uapi/linux/atalk.h

## Purpose
`atalk.h` defines AppleTalk userspace socket address structures and constants for DDP networking.

## Important APIs/Data Structures
Constants define AppleTalk port ranges, wildcard/broadcast address values, maximum DDP size and hops, and `SIOCATALKDIFADDR`. `struct atalk_addr` holds network and node. `struct sockaddr_at` adds family, port, and address. `struct atalk_netrange` describes network phase and first/last network values.

## Control Flow
Userspace creates AppleTalk sockets, fills `sockaddr_at` for bind/connect/send operations, and may use the ioctl to obtain or manipulate default interface addressing.

## Dependencies
The header includes `linux/types.h` and `asm/byteorder.h` through its source context for fixed integer fields.

## Integration Points
It integrates legacy AppleTalk protocol support, socket userspace, and networking tools.

## Risks
The protocol is legacy, and byte ordering of network identifiers must be handled consistently. Port and hop limits are small and should be validated by callers.

## Test/Build Signals
Signals include UAPI compilation, AppleTalk socket tests for bind/send/receive, ioctl compatibility checks, and structure layout tests.
