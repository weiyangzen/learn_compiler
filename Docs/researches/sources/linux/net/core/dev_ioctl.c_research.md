# Research: sources/linux/net/core/dev_ioctl.c

## Purpose
`dev_ioctl.c` implements network-device ioctl dispatch for interface queries, configuration changes, private driver ioctls, bonding, WAN settings, MII/PHY access, and hardware timestamping. It separates lockless/RCU-safe getters from privileged, RTNL-serialized mutations.

## Important APIs/data structures
- `dev_ioctl()` is the main dispatcher for `SIOC*` commands using `struct ifreq`.
- `dev_ifconf()` implements `SIOCGIFCONF` and handles compat `ifconf`/`ifreq` layouts.
- `dev_ifsioc_locked()` handles simple getters under RCU.
- `dev_ifsioc()` handles serialized mutations and driver-specific commands under RTNL.
- Hardware timestamp helpers include `net_hwtstamp_validate()`, `dev_get_hwtstamp_phylib()`, `dev_set_hwtstamp_phylib()`, `generic_hwtstamp_get_lower()`, and `generic_hwtstamp_set_lower()`.
- Driver ioctl adapters include `dev_siocbond()`, `dev_siocdevprivate()`, `dev_siocwandev()`, and `dev_eth_ioctl()` from `dev_api.c`.

## Control flow
`dev_ioctl()` normalizes the interface name, strips alias suffixes after `:`, and routes each command class. Simple getters load modules if needed and call `dev_ifsioc_locked()` under RCU. Mutating commands check `CAP_NET_ADMIN` in the right namespace, acquire `rtnl_net_lock()`, and call `dev_ifsioc()`. Unknown private ranges are passed to device-specific handlers; unsupported memory/link commands return `-ENOTTY`.

Hardware timestamp SET copies `hwtstamp_config` from userspace, converts and validates it, applies DSA conduit validation, then calls `dev_set_hwtstamp_phylib()` under netdev ops lock and copies any driver-adjusted config back. GET resolves either PHY or netdev provider and copies results back unless an unconverted driver already did so.

## Dependencies
The file depends on netdevice, inetdevice, etherdevice, rtnetlink, timestamp, phylib, PTP, wireless extensions, bridge, DSA stubs, netdev locks, and `dev.h`. It also depends on userspace copy helpers, capability checks, module autoloading, and driver `net_device_ops`.

## Integration points
This is a userspace syscall-facing bridge into `dev_api.c`, driver ops, phylib timestamping, DSA validation, ethtool, bonding, WAN, and private ioctl handlers. It calls address and RX-mode APIs for multicast add/delete and MAC changes. `dev_load()` integrates ioctl lookup with module autoloading.

## Risks
The dispatcher is security-sensitive: capability checks differ between global `capable(CAP_NET_ADMIN)`, namespace `ns_capable()`, and module loading permissions. Compat layout handling must preserve structure sizes. Hardware timestamp provider precedence can roll back netdev state if PHY setup fails, so error paths matter. Colon alias stripping temporarily mutates `ifr_name` and must restore it on return paths that need copyout.

## Test/build signals
There is no direct local test file. Build signals include exported generic timestamp helpers and compile-time dependencies on timestamp, phylib, DSA, wireless, bridge, and compat syscall support. Runtime validation comes from ioctl users and driver operation availability.
