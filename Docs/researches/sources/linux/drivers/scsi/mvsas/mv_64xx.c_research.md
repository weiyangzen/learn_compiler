# Research: sources/linux/drivers/scsi/mvsas/mv_64xx.c

## Purpose
Implements Marvell 88SE64xx-family hardware operations for the mvsas driver. It provides the chip-specific dispatch table used by common mvsas/libsas code for initialization, PHY control, interrupt handling, SATA register set management, PRD construction, and SPI access.

## Important APIs/Data Structures
The central exported object is `mvs_64xx_dispatch`. Important functions include `mvs_64xx_init`, `mvs_64xx_ioremap`, `mvs_64xx_isr_status`, `mvs_64xx_isr`, `mvs_64xx_phy_reset`, `mvs_64xx_phy_enable`, `mvs_64xx_phy_disable`, `mvs_64xx_assign_reg_set`, `mvs_64xx_free_reg_set`, `mvs_64xx_make_prd`, `mvs_64xx_fix_phy_info`, and SPI helpers. Data is driven by `struct mvs_info`, `struct mvs_phy`, `struct asd_sas_phy`, and 64xx `struct mvs_prd`.

## Control Flow
Initialization optionally resets the chip, powers/enables phys, configures PCI request size, applies PHY workarounds, programs DMA ring addresses, sets local SAS addresses, enables transmit per PHY, hard-resets each PHY, detects SAS/SATA port type, clears/masks PHY interrupts, configures endian bits and command/completion rings, sets interrupt coalescing, enables TX/RX, and unmasks central/SRS interrupts. The ISR checks global status, clears command-complete quickly, takes `mvi->lock`, and runs common full interrupt processing. PHY and SATA helpers are later called through the dispatch table by common command, discovery, and error paths.

## Dependencies
Includes `mv_sas.h`, `mv_64xx.h`, and `mv_chips.h`. It uses shared inline register helpers, PCI config access, DMA addresses allocated by `mv_init.c`, common functions such as `mvs_update_phyinfo`, `mvs_set_sas_addr`, `mvs_int_full`, and global `interrupt_coalescing`.

## Integration Points
Selected by `mv_init.c` for 6320, 6440, 6485, and compatible Areca/Adaptec/TTI chips. The dispatch table is invoked through `MVS_CHIP_DISP` by common mvsas probe, interrupt, queueing, reset, and PHY-control paths.

## Risks
Hardware sequencing is timing-sensitive, with multiple `msleep`/`mdelay` delays and reset polling. PCI versus SoC paths program different control registers. Register-set allocation is limited by `srs_sz` and must stay synchronized with SRS interrupt clearing. PRD fixup uses a bulk buffer filler for unused entries, and wrong lengths/addresses could corrupt DMA.

## Test/Build Signals
Build requires 64xx register definitions and common mvsas symbols. Runtime validation should cover probe/reset on supported IDs, PHY link-up and SAS/SATA detection, interrupt delivery, SATA register set allocation/free, PRD construction for scatterlists, interrupt coalescing sysfs changes, and SPI read/write command completion.
