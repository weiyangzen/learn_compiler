# Research: sources/linux/net/netfilter/ipset/Kconfig

## Purpose
This Kconfig file defines the ipset feature family and per-type configuration symbols. It enables the core IP set subsystem and individual bitmap, hash, and list set type modules used by Netfilter matches and targets.

## Important APIs/Data Structures
- `menuconfig IP_SET` is the top-level tristate and selects `NETFILTER_NETLINK`.
- `IP_SET_MAX` controls the default maximum number of sets, later overridden by the `max_sets` module parameter in `ip_set_core.c`.
- Per-type symbols include `IP_SET_BITMAP_IP`, `IP_SET_BITMAP_IPMAC`, `IP_SET_BITMAP_PORT`, `IP_SET_HASH_IP`, `IP_SET_HASH_IPMAC`, and other hash/list variants.

## Control Flow
The file is declarative. If `IP_SET` is enabled, the submenu exposes the maximum set count and type modules. Selected symbols are consumed by the ipset Makefile to include the corresponding object files.

## Dependencies
`IP_SET` depends on `INET && NETFILTER` and selects `NETFILTER_NETLINK`, matching the netlink command implementation in `ip_set_core.c`. Every type in this file depends on `IP_SET`.

## Integration Points
The top-level `sources/linux/net/netfilter/Kconfig` sources this file. `sources/linux/net/netfilter/ipset/Makefile` maps these symbols to `ip_set.o` and concrete type modules. `NETFILTER_XT_SET` in the parent Kconfig depends on `IP_SET` to expose Xtables match/target integration.

## Risks
Adding a type symbol without a matching Makefile object or module alias breaks autoload paths. Raising or mishandling `IP_SET_MAX` affects per-net memory allocation and the valid ID range in `ip_set_core.c`. Help text describes user-visible ipset behavior, so inaccurate dependencies can mislead kernel configuration.

## Test/Build Signals
Kconfig tests should enable `IP_SET=m` plus representative bitmap and hash types. Build signals are generated modules such as `ip_set.ko`, `ip_set_bitmap_ip.ko`, `ip_set_bitmap_ipmac.ko`, `ip_set_bitmap_port.ko`, `ip_set_hash_ip.ko`, and `ip_set_hash_ipmac.ko`.
