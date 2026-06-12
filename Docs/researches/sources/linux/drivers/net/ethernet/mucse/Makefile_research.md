# Research: sources/linux/drivers/net/ethernet/mucse/Makefile

## Purpose

This vendor Makefile dispatches Mucse Ethernet builds into the `rnpgbe` subdirectory when `CONFIG_MGBE` is enabled.

## Important APIs/data structures

- `obj-$(CONFIG_MGBE) += rnpgbe/` is the only build rule.

## Control flow

- Kbuild evaluates `CONFIG_MGBE`.
- If enabled, it descends into `rnpgbe/`, where the module object list is defined.

## Dependencies

- Depends on `sources/linux/drivers/net/ethernet/mucse/rnpgbe/Makefile`.
- Depends on `CONFIG_MGBE` from the local Kconfig file.

## Integration points

- Connects the vendor directory to the actual PCI driver implementation.
- Supports both built-in and modular builds via Kbuild tristate semantics.

## Risks

- A wrong config symbol or directory name would silently skip the driver.
- All object composition is delegated to the child Makefile, so build failures require checking that file next.

## Test/build signals

- With `CONFIG_MGBE` enabled, Kbuild should enter `mucse/rnpgbe/`.
- With the symbol disabled, no Mucse objects should be produced.
