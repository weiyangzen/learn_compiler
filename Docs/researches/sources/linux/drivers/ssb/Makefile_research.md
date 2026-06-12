# Research: sources/linux/drivers/ssb/Makefile

## Purpose
This Makefile maps SSB Kconfig symbols to object files and links them into the `ssb.o` subsystem object.

## Important APIs/Data Structures
The central build variable is `ssb-y`, extended by conditional fragments such as `ssb-$(CONFIG_SSB_PCIHOST)`, `ssb-$(CONFIG_SSB_DRIVER_PCICORE)`, and `ssb-$(CONFIG_SSB_DRIVER_GPIO)`. The final linkage rule is `obj-$(CONFIG_SSB) += ssb.o`.

## Control Flow
Core scanning and bus code are always included through `main.o` and `scan.o` when `CONFIG_SSB` is enabled. Optional support adds embedded helpers, SPROM support, host transports, built-in core drivers, and bridge drivers according to Kconfig selections.

## Dependencies
This file depends directly on the symbols defined in `drivers/ssb/Kconfig`. It also assumes object-level dependencies are satisfied by conditional compilation in the corresponding C files and headers.

## Integration Points
It ties Kconfig choices to implementation files: PCI host support builds `pci.o` and `pcihost_wrapper.o`, PCMCIA builds `pcmcia.o` and `bridge_pcmcia_80211.o`, SoC host builds `host_soc.o`, and built-in SSB core drivers are folded into the same `ssb.o` module or built-in object.

## Risks
Because many helpers are referenced from `main.c` regardless of feature shape through stubs or conditional definitions, missing an object here can cause link failures. The b43 PCI bridge is intentionally kept inside SSB for convenience even though it behaves like separate PCI bridge glue.

## Test/Build Signals
Build signals are link completeness across Kconfig combinations: minimal `CONFIG_SSB`, PCI-host builds, embedded MIPS builds, serial flash support, GPIO support, GigE support, and b43 PCI bridge enabled. A clean `make drivers/ssb/` under representative configs is the main validation.
