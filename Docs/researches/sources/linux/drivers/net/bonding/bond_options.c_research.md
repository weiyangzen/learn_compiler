# Research: sources/linux/drivers/net/bonding/bond_options.c

## Purpose
This file is the bonding driver's central option registry and mutation path. It defines the supported bond options, accepted symbolic/numeric values, mode and lifecycle restrictions, parsing rules, error reporting, and the per-option setter functions that update `struct bonding`, `struct bond_params`, and selected per-slave state.

## Important APIs/data structures
The core data model is the static `bond_opts[BOND_OPT_LAST]` table of `struct bond_option` entries, each with an id, sysfs/netlink name, value table, flags, unsupported modes, and setter callback. Value tables use `struct bond_opt_value` with symbolic strings such as `active-backup`, `layer3+4`, `fast`, `default`, `minval`, and `maxval`.

Important exported or externally used helpers include `bond_opt_get_by_name()`, `bond_opt_get_val()`, `bond_opt_parse()`, `__bond_opt_set()`, `__bond_opt_set_notify()`, `bond_opt_tryset_rtnl()`, `bond_opt_get()`, `bond_option_arp_ip_targets_clear()`, `bond_option_ns_ip6_targets_clear()`, `bond_slave_ns_maddrs_add()`, and `bond_slave_ns_maddrs_del()`.

## Control flow
Configuration writes enter through `__bond_opt_set()` or the sysfs wrapper `bond_opt_tryset_rtnl()`. The path asserts or obtains RTNL, validates dependencies through `bond_opt_check_deps()`, parses raw or table-driven values with `bond_opt_parse()`, then invokes the option's `.set` callback. On failure, `bond_opt_error_interpret()` translates common errors into log messages and netlink extack text.

Setter functions update specific behavior: mode switching resets incompatible monitoring and XDP/offload features; `miimon` and `arp_interval` are mutually exclusive timers; ARP and IPv6 NS target setters maintain target arrays and per-slave last-receive timestamps; active/primary slave setters coordinate failover selection under netpoll blocking; LACP setters call 802.3ad update helpers; `slaves` delegates to enslave/release; `queue_id`, priorities, and actor settings mutate per-slave or 802.3ad state.

## Dependencies
The file depends on bonding core structures and helpers from `<net/bonding.h>`, netdevice/RTNL locking, RCU accessors, delayed work, netpoll blocking, XDP compatibility checks, IPv4/IPv6 address parsing, neighbor discovery multicast mapping, and optional `CONFIG_IPV6` and `CONFIG_XFRM_OFFLOAD` paths.

## Integration points
`bond_sysfs.c` maps per-bond sysfs writes to option names in this table. Netlink code can call `__bond_opt_set()` with extack data. Bond creation and slave management code uses the clear/add/delete target helpers and multicast NS address helpers when slaves are attached, released, or validation mode changes.

## Risks
Most setters assume RTNL and interact with live link monitoring, so lock ordering and timer cancellation are critical. Raw-value options parse command strings such as `+ifname`, `-addr`, and `ifname:qid`; malformed input can return different legacy errors. ARP/NS target removal shifts arrays and per-slave timestamps, so off-by-one mistakes would affect monitoring. Mode changes implicitly reset or coerce monitoring settings, which is compatibility-sensitive user-visible behavior.

## Test/build signals
Build coverage comes from the bonding driver object using `<net/bonding.h>` declarations and optional IPv6/XFRM configurations. Runtime validation should exercise sysfs and netlink option writes, unsupported-mode failures, if-up and has-slaves restrictions, MII/ARP timer switching, ARP/NS target add/remove, active/primary failover, LACP option updates, and slave attach/release through the `slaves` option.
