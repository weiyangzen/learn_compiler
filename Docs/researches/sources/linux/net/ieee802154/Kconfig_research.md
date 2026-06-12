# Research: sources/linux/net/ieee802154/Kconfig

## Purpose

This Kconfig file defines the top-level IEEE 802.15.4 networking support menu and the optional socket and 6LoWPAN features under it.

## Important APIs and Data Structures

- `menuconfig IEEE802154` is a tristate enabling Low-Rate Wireless Personal Area Network support.
- `IEEE802154_NL802154_EXPERIMENTAL` enables experimental nl802154 support.
- `IEEE802154_SOCKET` enables the IEEE 802.15.4 socket interface and defaults to `y`.
- The file sources `net/ieee802154/6lowpan/Kconfig`.

## Control Flow

Kconfig exposes child options only inside `if IEEE802154`. Enabling `IEEE802154` causes the parent Makefile to build the core `ieee802154.o`; enabling socket or 6LoWPAN options adds their respective objects.

## Dependencies

This file has no explicit outer dependency in the listed snippet. It establishes the configuration context for IEEE 802.15.4 core, socket, experimental nl802154, and 6LoWPAN support.

## Integration Points

`sources/linux/net/ieee802154/Makefile` consumes `CONFIG_IEEE802154` and `CONFIG_IEEE802154_SOCKET`. The 6LoWPAN Kconfig file supplies `CONFIG_IEEE802154_6LOWPAN`, which is consumed by the 6LoWPAN Makefile.

## Risks

Changing the top-level symbol type or child option placement can alter module/built-in combinations for the entire stack. The socket interface defaults to enabled when the parent is enabled, so builds may include socket code unless explicitly disabled. Experimental nl802154 features are guarded by a bool and must stay aligned with conditional code in `nl802154.c` and `rdev-ops.h`.

## Test and Build Signals

Build signals include correct visibility of IEEE 802.15.4 options, successful all-y/all-m combinations for core and socket support, and conditional inclusion of experimental nl802154 and 6LoWPAN paths only when their symbols are enabled.
