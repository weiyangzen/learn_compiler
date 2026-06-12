# Research: sources/linux/drivers/net/ethernet/cirrus/Makefile

## Purpose
This Makefile maps Cirrus Ethernet Kconfig symbols to driver objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_CS89x0) += cs89x0.o` builds the common CS89x0 driver for ISA or platform variants.
- `obj-$(CONFIG_EP93XX_ETH) += ep93xx_eth.o` builds the EP93xx Ethernet driver.
- `obj-$(CONFIG_MAC89x0) += mac89x0.o` builds the Macintosh CS89x0 driver.

## Control Flow
Kbuild includes objects conditionally according to the resolved Kconfig symbols. `CS89x0_ISA` and `CS89x0_PLATFORM` select the shared `CS89x0` symbol, so both route to `cs89x0.o`.

## Dependencies
This file depends on symbols defined in the adjacent Cirrus Kconfig. The actual source objects are expected to live in the same directory.

## Integration Points
It is the build-system integration point for Cirrus Ethernet driver object selection.

## Risks
The Makefile is simple, but symbol/object mismatches would silently omit a driver or attempt to build a missing object. Shared `CS89x0` selection means ISA and platform variants must be mutually compatible with the same object.

## Test/Build Signals
Build matrix checks should confirm `cs89x0.o`, `ep93xx_eth.o`, and `mac89x0.o` are selected only when their corresponding config symbols are enabled.
