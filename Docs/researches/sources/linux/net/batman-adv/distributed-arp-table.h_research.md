# Research: sources/linux/net/batman-adv/distributed-arp-table.h

## Purpose
Declares the DAT public interface and feature-disabled stubs, plus inline helpers for assigning DAT ring addresses and counting DAT packet subtypes.

## Important APIs/data structures
When `CONFIG_BATMAN_ADV_DAT` is enabled, the header exposes DAT lifecycle, status update, ARP/DHCP snooping, broadcast-drop, cache-dump, own/originator address initialization, and counter functions. `BATADV_DAT_ADDR_MAX` defines the maximum ring address. Inline helpers assign `orig_node->dat_addr` and `bat_priv->dat.addr` using `batadv_choose_orig()`, and `batadv_dat_inc_counter()` updates DAT GET/PUT receive counters.

## Control flow
The header uses compile-time branching. Enabled builds call into `distributed-arp-table.c`; disabled builds provide inert functions returning false, zero, or `-EOPNOTSUPP` as appropriate. Address initialization is inline and called when originators or the primary interface become available.

## Dependencies
Depends on core batman-adv types, skb/netlink/netdevice definitions, packet subtype constants, and `originator.h` for `batadv_choose_orig()`.

## Integration points
Used by hard-interface primary-address updates, originator initialization, mesh ARP/DHCP TX/RX paths, broadcast forwarding, netlink DAT cache dumping, and counter accounting for DAT unicast 4-address subtypes.

## Risks
Feature-disabled stubs define forwarding behavior, so return values must stay conservative. The non-DAT stub for `batadv_dat_snoop_outgoing_arp_reply()` has a bool signature while the enabled declaration is void in this snapshot, which is a build-configuration risk worth checking against call sites and compiler coverage.

## Test/build signals
Build matrix should include DAT enabled and disabled. Enabled tests should assert address initialization and counter increments; disabled tests should compile call sites and confirm DAT does not intercept packets or expose cache dumps.
