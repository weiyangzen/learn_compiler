# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/Makefile

## Purpose
This Makefile defines how the MT7601U driver is built and which source objects compose the final `mt7601u.o`.

## Important APIs/Data Structures
`obj-$(CONFIG_MT7601U) += mt7601u.o` binds the driver to the Kconfig symbol. `mt7601u-objs` lists `usb.o init.o main.o mcu.o trace.o dma.o core.o eeprom.o phy.o mac.o util.o debugfs.o tx.o`. `CFLAGS_trace.o := -I$(src)` supports trace header inclusion.

## Control Flow
There is no runtime control flow. Kbuild expands the object list and links the component objects into the driver when enabled.

## Dependencies
It depends on Kbuild and the `CONFIG_MT7601U` symbol. The trace object needs the source directory include path for generated trace definitions.

## Integration Points
The file ties together the driver subsystems: USB transport, hardware init, mac80211 ops, MCU, tracing, DMA, EEPROM, PHY, MAC, utilities, debugfs, and TX.

## Risks
Omitting an object can produce unresolved symbols or disabled functionality. The trace include flag is important because trace headers are sensitive to include paths.

## Test/Build Signals
Build success of `mt7601u.o` or `mt7601u.ko` validates the object list. Tracepoint compilation validates `CFLAGS_trace.o`.
