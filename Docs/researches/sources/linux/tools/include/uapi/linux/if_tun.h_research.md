# Research: sources/linux/tools/include/uapi/linux/if_tun.h

## Purpose

`if_tun.h` defines the userspace ABI for the universal TUN/TAP device driver, including device flags, ioctl numbers, offload features, packet information headers, and TAP receive filters.

## Important APIs and Data Structures

Important ioctl macros include `TUNSETIFF`, `TUNSETPERSIST`, `TUNSETOWNER`, `TUNGETFEATURES`, `TUNSETOFFLOAD`, `TUNATTACHFILTER`, `TUNSETVNETHDRSZ`, `TUNSETQUEUE`, `TUNSETSTEERINGEBPF`, `TUNSETFILTEREBPF`, `TUNSETCARRIER`, and `TUNGETDEVNETNS`. Flags include `IFF_TUN`, `IFF_TAP`, `IFF_NO_PI`, `IFF_VNET_HDR`, `IFF_MULTI_QUEUE`, `IFF_ATTACH_QUEUE`, and `IFF_DETACH_QUEUE`. Data structures are `struct tun_pi` and `struct tun_filter`.

## Control Flow

Userspace opens the TUN device, configures it through ioctls, then reads and writes packets. If `IFF_NO_PI` is not set, each packet carries a `tun_pi` protocol header. TAP filters and BPF filters can restrict accepted Ethernet traffic.

## Dependencies

The header includes `<linux/types.h>`, `<linux/if_ether.h>`, and `<linux/filter.h>`, tying TAP filters to Ethernet address length and socket filter structures.

## Integration Points

It integrates virtual networking, VPNs, containers, emulators, BPF steering/filtering, and virtio-net header negotiation.

## Risks

Some flags overlap historically (`IFF_NO_PI` and `IFF_NOFILTER` share a value in different contexts). Cross-endian virtio-net header ioctls are configuration-dependent. Filter structures use flexible arrays and must be sized correctly.

## Test and Build Signals

Signals include TUN and TAP creation, multiqueue attach/detach, packet read/write with and without `tun_pi`, offload feature negotiation, and BPF/TAP filter behavior tests.
