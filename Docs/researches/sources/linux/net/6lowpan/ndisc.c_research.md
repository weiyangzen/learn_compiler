# Research: sources/linux/net/6lowpan/ndisc.c

## Purpose
This file supplies the 6LoWPAN-specific IPv6 Neighbor Discovery operations used when the 6LoWPAN device is backed by IEEE 802.15.4. Its job is to parse and emit short link-layer address options, update cached neighbour short-address state, and synthesize short-address based autoconfiguration addresses from router advertisements.

## Important APIs/data structures
- `lowpan_ndisc_ops` is the exported `struct ndisc_ops` hook table consumed by the IPv6 ND layer.
- `lowpan_ndisc_parse_options()` recognizes source and target link-layer address options for IEEE 802.15.4 lowpan devices.
- `lowpan_ndisc_802154_update()` writes parsed short addresses into `struct lowpan_802154_neigh` under the neighbour lock.
- `lowpan_ndisc_opt_addr_space()` and `lowpan_ndisc_fill_addr_option()` size and build short-address ND options.
- `lowpan_ndisc_prefix_rcv_add_addr()` calls address autoconfiguration helpers for short IID generation.

## Control flow
For received ND packets, generic ND parsing calls `parse_options`; if the device is IEEE 802.15.4 and the option length matches the short address encoding, the option is stored in the 802.15.4 option array. On neighbour updates with override semantics, the file selects source or target option by ICMPv6 message type, validates its encoded address length, converts big-endian wire bytes to little-endian IEEE 802.15.4 storage, and updates neighbour private data. For transmit, the IPv6 ND layer asks for option space and later asks to fill the option; this file uses either the neighbour short address for redirects or the wpan device short address for solicitations and advertisements. Router advertisement prefix processing may add an extra address based on a generated 802.15.4 short IID.

## Dependencies
The implementation depends on `net/6lowpan.h`, `net/addrconf.h`, `net/ndisc.h`, and local `6lowpan_i.h`. Most behavior is compiled only when `CONFIG_IEEE802154_6LOWPAN` is enabled. It relies on 802.15.4 helpers such as `lowpan_is_ll()`, `lowpan_802154_dev()`, short-address validators, endian conversion helpers, neighbour locks, and IPv6 address configuration helpers.

## Integration points
`lowpan_ndisc_ops` plugs into the 6LoWPAN netdevice setup outside this file. The neighbour cache stores the short address in lowpan-specific private neighbour data. IPv6 ND, address configuration, and the IEEE 802.15.4 lowpan device model all meet here.

## Risks
The code only accepts the short-address option length and otherwise lets normal ND parsing handle options; malformed lengths or duplicated options are rate-limited debug paths. Updates happen only on `NEIGH_UPDATE_F_OVERRIDE`, which is called out by a TODO and may miss non-override learning cases. Correct locking is important because neighbour private data is read and written under neighbour locks. Address generation depends on the short address being valid and configured on the underlying wpan device.

## Test/build signals
Build coverage requires `CONFIG_IEEE802154_6LOWPAN` and the 6LoWPAN stack. Useful runtime signals include ND packets that carry source/target short link-layer options, router advertisements with prefixes, and neighbour table entries showing valid short addresses. Debug messages identify duplicate options, invalid option lengths, and failed short-address prefix additions.
