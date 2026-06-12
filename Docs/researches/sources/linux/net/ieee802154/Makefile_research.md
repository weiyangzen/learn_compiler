# Research: sources/linux/net/ieee802154/Makefile

## Purpose

This Makefile defines the IEEE 802.15.4 core, socket module, and 6LoWPAN subdirectory build composition.

## Important APIs and Data Structures

- `obj-$(CONFIG_IEEE802154) += ieee802154.o` builds the core composite object.
- `obj-$(CONFIG_IEEE802154_SOCKET) += ieee802154_socket.o` builds the socket interface.
- `obj-y += 6lowpan/` always descends into the 6LoWPAN subdirectory so its own Kconfig can decide object inclusion.
- `ieee802154-y` includes `netlink.o`, `nl-mac.o`, `nl-phy.o`, `nl_policy.o`, `core.o`, `header_ops.o`, `sysfs.o`, `nl802154.o`, `trace.o`, and `pan.o`.
- `ieee802154_socket-y := socket.o`.

## Control Flow

Kbuild creates `ieee802154.o` from the listed core components when `CONFIG_IEEE802154` is enabled. The socket object is built separately when `CONFIG_IEEE802154_SOCKET` is enabled. `CFLAGS_trace.o := -I$(src)` adds include path handling for trace compilation.

## Dependencies

It depends on the Kconfig symbols from `sources/linux/net/ieee802154/Kconfig` and the 6LoWPAN subdirectory Makefile for optional lowpan objects.

## Integration Points

The composite object links core PHY registration, generic netlink handlers, policy definitions, MAC/PHY command handlers, header operations, sysfs support, nl802154, tracing, and PAN association helpers into one module/built-in unit.

## Risks

Removing or reordering components can create missing symbol references between the listed files. Because `nl802154.o` is always part of `ieee802154-y`, code-level `CONFIG_IEEE802154_NL802154_EXPERIMENTAL` guards must protect experimental paths rather than relying on object exclusion.

## Test and Build Signals

Build signals include successful composite object creation for `CONFIG_IEEE802154=y` and `m`, correct separate socket module creation, successful trace object compilation with its include path, and no unresolved references among netlink, core, header, and PAN helpers.
