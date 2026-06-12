# Research: sources/linux/drivers/nfc/st-nci/Makefile

## Purpose

This Makefile links the ST-NCI shared core and its I2C/SPI transport modules into the kernel build.

## Important APIs/Data Structures

- `st-nci-objs` combines `ndlc.o`, `core.o`, `se.o`, and `vendor_cmds.o`.
- `st-nci_i2c-objs` builds the I2C transport from `i2c.o`.
- `st-nci_spi-objs` builds the SPI transport from `spi.o`.
- `obj-$(CONFIG_NFC_ST_NCI*)` lines connect Kconfig symbols to composite objects.

## Control Flow

There is no runtime flow. Kbuild evaluates the selected symbols and emits built-in or module objects. The transport modules remain separate from the shared core but depend on exported NDLC/core symbols.

## Dependencies

The file depends on Kbuild composite-object syntax and on local Kconfig symbols. It reflects the runtime layering: transport drivers call NDLC, NDLC calls the shared ST-NCI core, and the core includes secure-element and vendor-command support.

## Integration Points

The shared `st-nci` module exports probe/remove and transport helpers used by `st-nci_i2c` and `st-nci_spi`. The object grouping also ensures vendor commands and secure-element callbacks are registered as part of the shared NCI core.

## Risks

Moving `ndlc.o`, `se.o`, or `vendor_cmds.o` out of the shared object would break core registration behavior or exported symbol availability. Module names contain hyphen/underscore combinations, so Kconfig help and tooling must use the exact generated names.

## Test/Build Signals

Build tests should compile the shared object plus each selected bus object. Link failures around `ndlc_probe`, `st_nci_probe`, `st_nci_se_init`, or `st_nci_vendor_cmds_init` indicate object-list or export mismatches.
