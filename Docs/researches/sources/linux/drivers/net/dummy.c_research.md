# Research: sources/linux/drivers/net/dummy.c

## Purpose
This file implements the Linux dummy netdevice driver. Dummy interfaces look like Ethernet devices but discard all transmitted packets, making them useful as stable routing endpoints, test devices, and lightweight virtual links.

## Important APIs/Data Structures
- `dummy_netdev_ops` provides init, transmit, address validation/change, async RX-mode update, stats, and carrier-change hooks.
- `dummy_link_ops` registers rtnetlink link kind `"dummy"` with setup and validation callbacks.
- `dummy_setup()` initializes Ethernet defaults, disables ARP/multicast behavior, marks the device no-queue, enables software offload features, assigns a random MAC, and sets unrestricted MTU bounds.
- `numdummies` is a module parameter controlling how many legacy `dummy%d` devices are created at module load.

## Control Flow
Module init registers the rtnetlink link type, takes the init-net rtnl lock, and creates `numdummies` default devices with `alloc_netdev()` and `register_netdevice()`. User-created devices also enter through rtnetlink and `dummy_setup()`. Transmit updates per-CPU lightweight TX packet/byte stats, timestamps the skb for software TX timestamp consumers, frees it, and returns success. Cleanup unregisters the rtnetlink link type, which handles devices created through it.

## Dependencies
The driver depends on the netdevice and rtnetlink cores, Ethernet helpers, ethtool timestamp-info helper, lightweight per-CPU stats, skb timestamping, module parameters, and netdevice lock-class helpers.

## Integration Points
Userspace can create devices through `ip link add type dummy` or rely on module-load `dummy%d` devices. The driver integrates with ethtool for timestamp capability reporting, rtnetlink address validation, carrier control through `ndo_change_carrier`, and normal netdevice statistics queries.

## Risks
The device intentionally drops all traffic while reporting successful transmission, so it must not be mistaken for a forwarding path. RX-mode changes are accepted but ignored. `numdummies` only affects init-net legacy creation, while rtnetlink can create additional instances. Stats are transmit-only lightweight counters, so receive-side counters remain absent.

## Test/Build Signals
Build is controlled by the dummy netdevice configuration. Runtime signals include successful registration of rtnetlink kind `dummy`, creation of `dummy%d` devices according to `numdummies`, successful `ip link add ... type dummy`, TX packet/byte counters increasing after sends, and carrier toggling through netlink.
