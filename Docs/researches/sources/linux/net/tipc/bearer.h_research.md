# Research: sources/linux/net/tipc/bearer.h

## Purpose
`bearer.h` declares TIPC bearer and media abstractions. It defines how generic TIPC code talks to media implementations, how bearers represent enabled interfaces, and which bearer operations are available to node, link, broadcast, and netlink code.

## Important APIs/Data Structures
Constants define media count, media address layout, media type IDs, minimum bearer MTU, and broadcast/replicast support flags. `struct tipc_media_addr` stores a 32-byte media-specific address, media ID, and broadcast flag. `struct tipc_media` is the media vtable for send, enable, disable, address conversions, default priority/tolerance/window/MTU, type ID, hardware address length, and name. `struct tipc_bearer` stores media-specific pointer, MTU, local and broadcast addresses, packet handler, RCU head, link properties, discovery pointer, plane, encapsulation header length, up flag, and refcount. `struct tipc_bearer_names` splits bearer names into media and interface components.

## Control Flow
Media implementations provide `struct tipc_media` instances and call generic helpers for L2 enable/disable/send when appropriate. Generic code looks up bearers in the per-net bearer array, holds references, sends unicast or broadcast queues, and updates destination counts. Inline `tipc_mtu_bad()` rejects netdevices whose MTU cannot fit TIPC headers; `tipc_loopback_trace()` clones packets to loopback when packet taps are active.

## Dependencies
The header depends on `netlink.h`, `core.h`, `msg.h`, generic netlink, netdevice packet types, and optional external media objects `eth_media_info`, `ib_media_info`, and `udp_media_info` according to configuration.

## Integration Points
`bearer.c` implements the declared APIs. `bcast.c`, `core.c`, node/link code, netlink code, and media-specific files use this header to enable media, transmit packets, query MTU, manage bearer lifecycle, and apply bearer properties.

## Risks
The media vtable is trusted to initialize fields marked media-owned in `struct tipc_bearer`. RCU and refcount rules are exposed through the API, so callers must hold or dereference bearers correctly. Minimum MTU and encapsulation header length must remain consistent with message header sizes. Optional media declarations must match Kconfig and Makefile inclusion.

## Test/Build Signals
Build signals include successful compilation for Ethernet-only, UDP media, InfiniBand media, and crypto combinations. Runtime signals include bearer netlink commands, media address formatting/conversion, MTU validation, broadcast support detection, send path operation, and loopback trace behavior.
