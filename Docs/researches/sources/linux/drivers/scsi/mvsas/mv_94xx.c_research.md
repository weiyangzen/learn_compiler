# Research: sources/linux/drivers/scsi/mvsas/mv_94xx.c

## Purpose
Implements Marvell 88SE94xx-family hardware operations for the mvsas driver. It supports 6 Gbps PHY setup, family-specific interrupt routing, SGPIO LED control, SATA register-set allocation, PRD construction, SPI access, and DMA workarounds.

## Important APIs/Data Structures
The central exported object is `mvs_94xx_dispatch`. Important functions include `mvs_94xx_init`, `mvs_94xx_ioremap`, `mvs_94xx_isr_status`, `mvs_94xx_isr`, `mvs_94xx_phy_reset`, `mvs_94xx_phy_enable`, `mvs_94xx_phy_disable`, `mvs_94xx_config_reg_from_hba`, `mvs_94xx_assign_reg_set`, `mvs_94xx_make_prd`, `mvs_94xx_fix_phy_info`, `mvs_94xx_non_spec_ncq_error`, and `mvs_94xx_gpio_write`. It uses revision IDs, `struct phy_tuning`, `struct ffe_control`, `struct hba_info_page`, `struct mvs_prd`, and `struct mvs_prd_imt`.

## Control Flow
Initialization maps per-core register windows, applies revision-specific PHY tuning defaults, configures global PHY support, programs DMA rings, disables/enables each PHY around SAS address and tuning setup, hard-resets phys, detects port type, masks PHY interrupts, configures endian and command queue state, enables TX/RX, unmasks central/SRS/PHY interrupts, tunes link timers, and initializes SGPIO. Interrupt status is read from shared host registers, then each core handles only its SAS_A/SAS_B bit. Runtime helpers allocate SATA register sets through a 64-bit bitmap, build packed PRDs, fix active command and DMA errata, and translate libsas GPIO writes into SGPIO LED registers.

## Dependencies
Includes `mv_sas.h`, `mv_94xx.h`, and `mv_chips.h`. It depends on common mvsas functions such as `mvs_int_full`, `mvs_update_phyinfo`, `mvs_release_task`, `mvs_find_dev_by_reg_set`, and `mvs_set_sas_addr`, plus PCI revision values and global `interrupt_coalescing`.

## Integration Points
Selected by `mv_init.c` for 9180, 9480, 9445, 9485, Areca 1320, and OCZ/TTI/Marvell extension IDs. Its dispatch callbacks are used by common mvsas probe, libsas PHY control, queueing, interrupt handling, SATA/STP management, SPI access, and GPIO/SGPIO LED control.

## Risks
Revision-specific PHY tuning and DMA workarounds are fragile; A0/B0/C revisions follow different paths. Register window arithmetic in ioremap/iounmap must be reversed exactly. SGPIO writes iterate bit-level LED state across hosts and can reject unsupported register types or ranges. Non-specific NCQ error handling releases tasks based on register-set lookup and depends on valid device mapping.

## Test/Build Signals
Build requires 94xx register definitions and common mvsas symbols. Runtime tests should cover supported PCI IDs, dual-core interrupt routing, 6 Gbps link setup, PHY tuning defaults from erased HBA info, SATA register-set bitmap allocation, SGPIO activity/location/fail LEDs, non-specific NCQ error recovery, SPI commands, and interrupt coalescing updates.
