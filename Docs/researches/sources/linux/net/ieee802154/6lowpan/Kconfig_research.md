# Research: sources/linux/net/ieee802154/6lowpan/Kconfig

## Purpose

This Kconfig file defines `IEEE802154_6LOWPAN`, the option that enables IPv6 header compression and 6LoWPAN support over IEEE 802.15.4 links.

## Important APIs and Data Structures

- `config IEEE802154_6LOWPAN` is a tristate symbol.
- It depends on the generic `6LOWPAN` subsystem.
- Its prompt is "6lowpan support over IEEE 802.15.4".
- The help text identifies the feature as IPv6 compression over IEEE 802.15.4.

## Control Flow

Kconfig selection controls whether the build system descends into the IEEE 802.15.4 6LoWPAN object. When enabled as built-in or module, the Makefile builds `ieee802154_6lowpan.o` from the 6LoWPAN implementation files.

## Dependencies

The only explicit dependency is `6LOWPAN`; the file is sourced from the parent IEEE 802.15.4 Kconfig, so it is presented under the broader `IEEE802154` menu context.

## Integration Points

The parent `sources/linux/net/ieee802154/Kconfig` sources this file. `sources/linux/net/ieee802154/6lowpan/Makefile` consumes `CONFIG_IEEE802154_6LOWPAN` to build the module.

## Risks

Because this option only depends on generic `6LOWPAN`, behavior also relies on the surrounding parent menu ensuring IEEE 802.15.4 stack availability. Incorrect dependency changes could allow 6LoWPAN-over-802.15.4 code to build without required lower-layer symbols.

## Test and Build Signals

Build signals include the symbol appearing under the IEEE 802.15.4 menu, successful `m` and `y` builds when generic `6LOWPAN` is enabled, and no 6LoWPAN objects built when the symbol is disabled.
