# Research: sources/linux/net/ieee802154/6lowpan/Makefile

## Purpose

This Makefile builds the IEEE 802.15.4 6LoWPAN module when `CONFIG_IEEE802154_6LOWPAN` is enabled.

## Important APIs and Data Structures

- `obj-$(CONFIG_IEEE802154_6LOWPAN) += ieee802154_6lowpan.o` declares the composite object.
- `ieee802154_6lowpan-y := core.o rx.o reassembly.o tx.o` lists the component objects.

## Control Flow

Kbuild includes the composite object only when the Kconfig symbol is enabled. The component list determines module link order: core lifecycle/link registration, RX packet handling, fragment reassembly, and TX header/framing support are linked into one unit.

## Dependencies

It depends on the parent directory's build including `obj-y += 6lowpan/` and on the `CONFIG_IEEE802154_6LOWPAN` Kconfig symbol.

## Integration Points

The object combines `core.c`, `rx.c`, `reassembly.c`, and `tx.c`, which share private declarations through `6lowpan_i.h`. The resulting module exports an rtnetlink `"lowpan"` link kind through the code in `core.c`.

## Risks

Removing one component from the composite object would leave unresolved private symbols or missing runtime behavior. Link order is simple here, but lifecycle functions in `core.o` depend on reassembly and RX/TX symbols being available in the same module.

## Test and Build Signals

Build signals include successful creation of `ieee802154_6lowpan.o` or the corresponding module, no unresolved references to private lowpan helpers, and correct exclusion of all component objects when `CONFIG_IEEE802154_6LOWPAN` is unset.
