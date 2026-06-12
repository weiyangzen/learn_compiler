# Research: sources/linux/drivers/net/can/sja1000/Makefile

## Purpose
This Makefile maps SJA1000 Kconfig symbols to the common controller object and each supported bus/card-specific adapter object.

## Important APIs/data structures
- `obj-$(CONFIG_CAN_SJA1000) += sja1000.o` builds the shared SJA1000 core.
- Adapter mappings build `ems_pci.o`, `ems_pcmcia.o`, `f81601.o`, `kvaser_pci.o`, `peak_pci.o`, `peak_pcmcia.o`, `plx_pci.o`, `sja1000_isa.o`, `sja1000_platform.o`, and `tscan1.o`.

## Control flow
There is no runtime control flow. Kbuild includes each object according to its configuration symbol.

## Dependencies
The Makefile depends on Kbuild and the Kconfig symbols from the same directory. Adapter objects depend on the common declarations in `sja1000.h` and the core object being built when the parent is enabled.

## Integration points
Each listed adapter registers one or more SJA1000-backed netdevices through common SJA1000 APIs. The Makefile is the build-time integration point between Kconfig selection and those C files.

## Risks
Missing or incorrect object mappings break selected hardware support. Adding a new adapter requires a matching Kconfig symbol and Makefile entry.

## Test/build signals
Build validation is enabling each config as built-in or module and confirming the expected object is compiled and linked.
