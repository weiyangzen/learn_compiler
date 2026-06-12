# Research: sources/linux/drivers/mtd/nand/raw/brcmnand/bcmbca_nand.c

## Purpose
This file is the BCMBCA glue layer for the shared Broadcom NAND controller. It supplies controller-ready interrupt handling and a platform-specific flash-cache read helper that avoids unsafe unaligned memory access on the NAND cache.

## Important APIs and Data Structures
`struct bcmbca_nand_soc` embeds `struct brcmnand_soc` and stores an interrupt base. Registers are `BCMBCA_NAND_INT_STATUS` and `BCMBCA_NAND_INT_EN`; `BCMBCA_CTLRDY` is the controller-ready bit. `bcmbca_read_data_bus()` is installed as `soc->read_data_bus`.

## Control Flow
Probe allocates state, maps named resource `nand-int-base`, assigns `ctlrdy_ack`, `ctlrdy_set_enabled`, and `read_data_bus`, then delegates to `brcmnand_probe()`. The interrupt ack hook clears the controller-ready bit when present. The enable hook sets or clears the ready bit in the interrupt-enable register.

For data-bus reads, `bcmbca_read_data_bus()` checks alignment of both flash cache and destination buffer. If both satisfy the architecture-specific alignment requirement, it uses normal `memcpy`; otherwise it falls back to `memcpy_fromio()`.

## Dependencies
The file depends on MMIO/platform/OF helpers and `brcmnand.h`. It matches device-tree compatible `brcm,nand-bcm63138` and requires `nand-int-base`.

## Integration Points
It registers platform driver `bcmbca_nand` and uses the exported core remove and PM hooks. The core calls `read_data_bus` from PIO read paths and uses the interrupt hooks through its SoC IRQ wrapper.

## Risks
The custom `memcpy` optimization relies on strict alignment checks; incorrect requirements can break on ARM64 or non-ARM64 builds. The compatible name is BCM63138 despite the file being BCMBCA glue, so DT matching must be deliberate. Missing interrupt resource blocks probe.

## Test and Build Signals
Build requires `CONFIG_MTD_NAND_BRCMNAND_BCMBCA`. Runtime signals include successful named-resource mapping, correct controller-ready interrupt acknowledgement, successful page reads on both aligned and unaligned buffers, and normal core NAND scan/MTD registration.
