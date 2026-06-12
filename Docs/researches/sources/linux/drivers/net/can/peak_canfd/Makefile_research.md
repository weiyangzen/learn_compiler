# Research: sources/linux/drivers/net/can/peak_canfd/Makefile

## Purpose
This Makefile builds the PEAK-System PCIe CAN FD driver as a composite object from transport-specific PCIe code and shared uCAN CAN FD logic.

## Important APIs/data structures
The key entries are `obj-$(CONFIG_CAN_PEAK_PCIEFD) += peak_pciefd.o` and `peak_pciefd-y := peak_pciefd_main.o peak_canfd.o`. The composite object links the PCI board driver with the common PEAK CAN FD netdevice/protocol implementation.

## Control flow
When `CONFIG_CAN_PEAK_PCIEFD` is enabled, kbuild compiles both component source files and links them into one module or built-in object named `peak_pciefd`.

## Dependencies
The Makefile relies on Kconfig to ensure PCI availability. `peak_pciefd_main.c` uses functions and structures declared in `peak_canfd_user.h` and implemented in `peak_canfd.c`, so the composite object is required.

## Integration points
The parent CAN build includes this directory when selected. Module loading registers the PCI driver from `peak_pciefd_main.c`, while netdevice operations come from the shared `peak_canfd.c` implementation.

## Risks
Changing the object order or omitting `peak_canfd.o` would break linkage for `alloc_peak_canfd_dev()` and RX message handlers. Renaming the composite object changes the module name used by users and aliases.

## Test/build signals
With `CONFIG_CAN_PEAK_PCIEFD=m`, the build should emit `peak_pciefd.ko`; with built-in configuration, both objects should link without unresolved uCAN helper symbols.
