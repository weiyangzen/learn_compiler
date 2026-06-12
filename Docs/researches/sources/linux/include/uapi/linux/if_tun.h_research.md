# Research: sources/linux/include/uapi/linux/if_tun.h

## Purpose
Defines the TUN/TAP character-device ioctl ABI, packet-info header, multicast filter structure, device flags, offload flags, and feature bits.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI__IF_TUN_H`, 58 object-like macros, 0 function-like macros, 2 named struct/union declarations, 0 enum declarations. Named structures/unions: `tun_pi`, `tun_filter`. Enum namespaces: none. Function-like helper macros: none. Dominant constant families: `TUN_F` (9), `IFF_TUN` (2), `IFF_NAPI` (2), `IFF_NO` (2), `TUN_READQ` (1), `TUN_TUN` (1), `TUN_TAP` (1), `TUN_TYPE` (1).

Representative constants and aliases:
- `TUN_READQ_SIZE` = `500`
- `TUN_TUN_DEV` = `IFF_TUN`
- `TUN_TAP_DEV` = `IFF_TAP`
- `TUN_TYPE_MASK` = `0x000f`
- `TUNSETNOCSUM` = `_IOW('T', 200, int)`
- `TUNGETIFF` = `_IOR('T', 210, unsigned int)`
- `TUNSETFILTEREBPF` = `_IOR('T', 225, int)`
- `IFF_DETACH_QUEUE` = `0x0400`
- `TUN_F_USO6` = `0x40`
- `TUN_F_UDP_TUNNEL_GSO` = `0x080`
- `TUN_F_UDP_TUNNEL_GSO_CSUM` = `0x100`
- `TUN_PKT_STRIP` = `0x0001`
- `TUN_FLT_ALLMULTI` = `0x0001`
- `TUNSETDEBUG` = `_IOW('T', 201, int)`

## Control Flow
User space opens /dev/net/tun, calls TUNSETIFF and optional TUNSET* ioctls, then reads/writes packets with or without tun_pi and virtio-net headers depending on flags.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`, `<linux/if_ether.h>`, `<linux/filter.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
VPNs, containers, virtual machines, qemu, vhost, BPF steering/filtering, and netdevice creation code rely on these constants.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Flag interactions are subtle: NO_PI changes packet framing, VNET_HDR changes per-packet metadata, MULTI_QUEUE changes fd semantics, and endian-specific vnet controls affect guests.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
TUN/TAP selftests, qemu/vhost smoke tests, ioctl compatibility, and offload flag validation are strong signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
