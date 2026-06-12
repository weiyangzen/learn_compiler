# Research: sources/linux/net/6lowpan/core.c

## Purpose

`core.c` registers and unregisters 6LoWPAN net devices, initializes per-device IPHC context state, handles 802.15.4 short-address SLAAC, reacts to netdevice events, and initializes the 6LoWPAN core module.

## Important APIs/Data Structures

- Registration APIs: `lowpan_register_netdevice()`, `lowpan_register_netdev()`, `lowpan_unregister_netdevice()`, and `lowpan_unregister_netdev()`.
- Address helper: `addrconf_ifid_802154_6lowpan()`.
- Netdevice notifier: `lowpan_event()` and `lowpan_notifier`.
- Module hooks: `lowpan_module_init()` and `lowpan_module_exit()`.
- Per-device state used here: `lowpan_dev(dev)->lltype`, `lowpan_dev(dev)->ctx.lock`, and `lowpan_dev(dev)->ctx.table[]`.

## Control Flow

Registration sets address length based on link-layer type, sets `dev->type` to `ARPHRD_6LOWPAN`, forces IPv6 minimum MTU, stores the lowpan link-layer type, initializes the IPHC context table ids and lock, assigns lowpan neighbor-discovery ops, registers the netdevice, and creates per-device debugfs files.

Unregistration unregisters the netdevice and removes debugfs state. The `_netdev` wrappers take and release RTNL around the lower-level registration functions.

The notifier ignores non-6LoWPAN devices. On `NETDEV_UP` or `NETDEV_CHANGE`, IEEE 802.15.4 devices with valid short address state get a link-local address derived from PAN id and short address. On `NETDEV_DOWN`, all IPHC contexts are marked inactive.

Module init creates global debugfs state, registers the netdevice notifier, and asynchronously requests common NHC modules. Module exit removes debugfs state and unregisters the notifier.

## Dependencies

This file depends on netdevice registration, RTNL, IPv6 addrconf, 6LoWPAN device helpers, IEEE 802.15.4 address helpers, neighbor discovery ops declared elsewhere, and debugfs hooks from `6lowpan_i.h`.

## Integration Points

Lower-layer 802.15.4 and Bluetooth 6LoWPAN drivers call the exported registration helpers. `debugfs.c` supplies debugfs implementations when enabled. `iphc.c` consumes the initialized context table for header compression. NHC modules requested at init provide next-header compression handlers.

## Risks

The switch over link-layer type has no default case, so new `enum lowpan_lltypes` values require explicit address length handling. Debugfs initialization happens after successful netdevice registration; error paths before that do not need cleanup. On device down, clearing context active bits affects subsequent IPHC decompression/compression. The 802.15.4 SLAAC helper rejects invalid or all-zero short address combinations and must preserve byte order.

## Test/Build Signals

Build signals include `CONFIG_6LOWPAN` with and without `CONFIG_6LOWPAN_DEBUGFS`. Runtime signals include successful registration of 6LoWPAN devices as `ARPHRD_6LOWPAN`, IPv6 minimum MTU, link-local address creation for valid IEEE 802.15.4 short addresses, inactive contexts after device down, and module requests for `nhc_*` handlers.
