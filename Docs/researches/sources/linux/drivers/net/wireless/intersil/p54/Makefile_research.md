# Research: sources/linux/drivers/net/wireless/intersil/p54/Makefile

## Purpose
This Makefile builds the Prism54 common module and bus-specific front-end modules.

## Important APIs/data structures
`p54common-objs` contains `eeprom.o`, `fwio.o`, `txrx.o`, and `main.o`. `p54common-$(CONFIG_P54_LEDS)` conditionally adds `led.o`. Module rules build `p54common.o`, `p54usb.o`, `p54pci.o`, and `p54spi.o` from `CONFIG_P54_COMMON`, `CONFIG_P54_USB`, `CONFIG_P54_PCI`, and `CONFIG_P54_SPI`.

## Control flow
Kbuild composes `p54common.o` from shared objects, optionally includes LED support, then builds selected transport front ends. Bus modules depend on shared exported symbols from the common module.

## Dependencies
The file depends on Kbuild composite-object syntax and Kconfig symbols defined in the same directory's Kconfig.

## Integration points
It wires together the source files in this subset: EEPROM parsing, firmware I/O, common mac80211 glue, optional LEDs, and PCI/SPI bus front ends. USB and `txrx.o` are outside this specific work item but are part of the common build relationship.

## Risks
Removing an object from `p54common-objs` can leave exported APIs undefined for bus drivers. Conditional LED inclusion must match `CONFIG_P54_LEDS` guards in headers and common code.

## Test/build signals
Expected build products are `p54common.o` and selected front-end objects. Link-time undefined symbol errors are the main signal that common/front-end object composition is wrong.
