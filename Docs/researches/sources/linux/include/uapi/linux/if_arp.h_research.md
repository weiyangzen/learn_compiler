# Research: sources/linux/include/uapi/linux/if_arp.h

## Purpose
This header defines ARP hardware type constants, ARP ioctl request structures, ARP table flags, and the wire-format ARP header for Linux UAPI consumers.

## Important APIs and Data Structures
`ARPHRD_*` constants identify link-layer device types such as Ethernet, InfiniBand, PPP, loopback, tunnels, IEEE 802 media, CAN, MCTP, and no-header/void values. `struct arpreq` and `arpreq_old` carry ARP table ioctl data. `ATF_*` flags describe completed, permanent, published, netmask, and no-publish entries. `struct arphdr` is the packet header.

## Control Flow
ARP table ioctl users fill `arpreq` fields and issue socket ioctls. Packet parsers inspect `arphdr` hardware/protocol types and lengths before reading addresses that follow the fixed header.

## Dependencies
It includes `<linux/netdevice.h>`.

## Integration Points
It integrates with neighbor/ARP management, socket ioctls, packet capture decoders, and network-device type reporting through `arphrd` values.

## Risks
Hardware type does not imply a fixed address length for all protocols, so packet parsers must honor length fields. ARP table ioctl structures are legacy ABI and should be handled carefully across architectures.

## Test and Build Signals
Build signals include network tools compiling. Runtime signals include ARP table add/delete/query behavior, correct hardware-type reporting, packet parsing for Ethernet ARP, and safe handling of non-Ethernet ARP-like media.
