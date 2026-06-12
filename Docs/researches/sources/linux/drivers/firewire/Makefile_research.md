# Research: sources/linux/drivers/firewire/Makefile

## Purpose
This Makefile wires FireWire Kconfig symbols to kernel objects. It aggregates the FireWire core from several implementation files and conditionally builds controller, protocol, analyzer, DMA-init, and KUnit test objects.

## Important APIs/Data Structures
`firewire-core-y` includes `core-trace.o`, `core-card.o`, `core-cdev.o`, `core-device.o`, `core-iso.o`, `core-topology.o`, and `core-transaction.o`. `firewire-ohci-y`, `firewire-sbp2-y`, and `firewire-net-y` map to their respective implementation objects. `obj-$(CONFIG_...)` lines bind Kconfig symbols to `firewire-core.o`, `firewire-ohci.o`, `firewire-sbp2.o`, `firewire-net.o`, `nosy.o`, `init_ohci1394_dma.o`, and selected KUnit test objects.

## Control Flow
Kbuild evaluates the `obj-*` variables after configuration. When `CONFIG_FIREWIRE` is enabled, Kbuild links the aggregate `firewire-core.o` from the `firewire-core-y` list. Optional modules follow their own config symbols.

## Dependencies
The Makefile depends on the Kbuild object aggregation model and the symbols defined in `Kconfig`. It assumes the listed source files exist in the same directory.

## Integration Points
It is the build integration point for the core files researched in this group. `device-attribute-test.c` is not listed here because it is conditionally included from `core-device.c`; other KUnit tests are standalone objects.

## Risks
Any mismatch between Kconfig and Makefile symbols can silently omit features or tests. Because tracepoints are in `core-trace.o`, excluding it from `firewire-core-y` would break `CREATE_TRACE_POINTS` ownership. Conditional include tests such as `device-attribute-test.c` require care because they do not appear as independent Makefile objects.

## Test/Build Signals
Build signals are successful `CONFIG_FIREWIRE=m/y` builds and generation of `firewire-core.o` with all listed core objects. KUnit-specific configs should produce the standalone test objects listed here, while `FIREWIRE_KUNIT_DEVICE_ATTRIBUTE_TEST` should be verified through `core-device.c` compilation.
