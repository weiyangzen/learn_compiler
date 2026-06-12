# Research: sources/linux/include/uapi/linux/if.h

## Purpose
This header defines core Linux network interface UAPI types and constants. It includes interface flags, interface/protocol setting constants, name sizes, `ifmap`, `if_settings`, `ifreq`, and `ifconf` structures used by classic socket ioctls.

## Important APIs and Data Structures
`enum net_device_flags` defines `IFF_*` state/capability bits, with `IFF_VOLATILE` grouping runtime-changing flags. `IF_IFACE_*` and `IF_PROTO_*` constants describe HDLC/serial interface settings. `struct ifmap`, `if_settings`, `ifreq`, and `ifconf` carry hardware mapping, protocol payloads, per-interface requests, and interface lists. Macros map `ifr_*` names onto union members.

## Control Flow
User space fills an `ifreq` with an interface name and the relevant union member, then uses socket ioctls to query or set flags, addresses, MTU, hardware address, queue length, or protocol settings. `ifconf` is used for bulk interface enumeration.

## Dependencies
It includes libc-compat, Linux type/socket/compiler headers, system socket headers in user contexts, and `linux/hdlc/ioctl.h` for protocol-specific settings.

## Integration Points
This is a foundational networking ABI used by interface tools, socket ioctl handlers, drivers, and compatibility layers.

## Risks
`struct ifreq` is union-based, so callers must match ioctl command to the correct member. Interface names are size-limited. Some flags are volatile and should not be blindly restored.

## Test and Build Signals
Build signals include nearly all networking tools compiling. Runtime signals include successful interface flag get/set, address/MTU/hardware-address operations, `ifconf` enumeration, and HDLC protocol configuration where supported.
