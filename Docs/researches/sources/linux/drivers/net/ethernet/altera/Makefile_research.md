# Research: sources/linux/drivers/net/ethernet/altera/Makefile

## Purpose
This Makefile defines the composite object for the Altera Triple-Speed Ethernet driver.

## Important APIs and Data Structures
`obj-$(CONFIG_ALTERA_TSE) += altera_tse.o` creates the driver object. `altera_tse-objs` is composed from `altera_tse_main.o`, `altera_tse_ethtool.o`, `altera_msgdma.o`, `altera_sgdma.o`, and `altera_utils.o`.

## Control Flow
Kbuild links all listed component objects into `altera_tse.o` when `CONFIG_ALTERA_TSE` is enabled. The SGDMA and MSGDMA implementations are always compiled with the driver, leaving runtime selection to main-driver logic outside this subset.

## Dependencies
The rule depends on the `ALTERA_TSE` Kconfig symbol. The component list assumes the main, ethtool, utility, SGDMA, and MSGDMA sources are present.

## Integration Points
The files in this work item, `altera_msgdma.c` and `altera_sgdma.c`, are part of the composite driver and provide DMA operation implementations consumed by `altera_tse_main.o`.

## Risks
Because both DMA backends are always in the composite object, build failures in either backend break the whole driver even if a platform uses only one DMA type. Adding or renaming component files requires updating this object list.

## Test and Build Signals
Kernel builds with `CONFIG_ALTERA_TSE=m` should compile each component and produce the Altera TSE module. Built-in builds should link `altera_tse.o` into vmlinux.
