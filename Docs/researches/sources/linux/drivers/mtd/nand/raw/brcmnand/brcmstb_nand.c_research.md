# Research: sources/linux/drivers/mtd/nand/raw/brcmnand/brcmstb_nand.c

## Purpose
This file is the minimal Broadcom STB glue driver for the shared BRCMNAND core. It represents platforms where the core can use standard MMIO registers and standard interrupt handling without SoC-specific hook data.

## Important APIs and Data Structures
The file defines the OF match table for `brcm,brcmnand` and a platform probe function `brcmstb_nand_probe()` that calls `brcmnand_probe(pdev, NULL)`.

## Control Flow
When a matching platform device probes, the glue passes `NULL` SoC hooks to the core. Removal is handled directly by `brcmnand_remove()`, and suspend/resume use `brcmnand_pm_ops`.

## Dependencies
The file depends on platform-device/module APIs, OF match declarations, and `brcmnand.h`.

## Integration Points
It registers platform driver `brcmstb_nand`. The core handles all controller resources, IRQs, child chip-select scanning, ECC setup, and MTD registration.

## Risks
This glue is only suitable where no special interrupt controller, bus-endian switching, non-MMIO register window, or data-bus workaround is needed. Its generic compatible may overlap with more specific glue drivers, making Makefile link order important.

## Test and Build Signals
Build requires `CONFIG_MTD_NAND_BRCMNAND_BRCMSTB`. Runtime signals include binding to `brcm,brcmnand`, successful core probe with `soc == NULL`, standard controller-ready IRQ handling, and successful MTD registration for child `brcm,nandcs` nodes.
