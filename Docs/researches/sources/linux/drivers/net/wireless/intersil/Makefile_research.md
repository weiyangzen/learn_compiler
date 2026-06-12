# Research: sources/linux/drivers/net/wireless/intersil/Makefile

## Purpose
This Makefile routes enabled Intersil wireless builds into the p54 subdirectory.

## Important APIs/data structures
The only build rule is `obj-$(CONFIG_P54_COMMON) += p54/`, which descends into `drivers/net/wireless/intersil/p54` when common Prism54 support is enabled.

## Control flow
Kbuild evaluates `CONFIG_P54_COMMON`; if it is built-in or modular, the p54 directory participates in the build with the same mode.

## Dependencies
The file depends on Kbuild directory recursion semantics and the `CONFIG_P54_COMMON` Kconfig symbol from `p54/Kconfig`.

## Integration points
It links the vendor-level Intersil directory to the actual p54 common, USB, PCI, and SPI object rules.

## Risks
If `CONFIG_P54_COMMON` is not selected, bus-specific p54 objects cannot be built from this directory. The Makefile intentionally contains no rule for other Intersil drivers in this subset.

## Test/build signals
Build signals are Kbuild entering `drivers/net/wireless/intersil/p54/` and producing `p54common`, `p54pci`, `p54spi`, or `p54usb` objects according to downstream config.
