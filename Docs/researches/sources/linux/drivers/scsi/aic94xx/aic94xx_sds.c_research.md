# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_sds.c

## Purpose

`aic94xx_sds.c` reads and writes AIC94xx shared data structures stored in on-chip memory and flash. It discovers BIOS/CHIM information, manufacturing data, SAS addresses, PHY enablement and link-rate defaults, CTRL-A user settings, and flash device type. It also exposes flash segment verify/write/erase helpers.

This file feeds the adapter hardware profile used by sequencer initialization, PHY setup, and SATA address generation.

## Important APIs and Data Structures

Public functions include `asd_read_ocm`, `asd_read_flash`, `asd_verify_flash_seg`, `asd_write_flash_seg`, `asd_chk_write_status`, `asd_erase_nv_sector`, and `asd_check_flash_type`.

OCM structures include `asd_ocm_dir_ent`, `asd_ocm_dir`, and `asd_bios_chim_struct`. Flash and manufacturing structures include `asd_flash_de`, `asd_flash_dir`, `asd_manuf_sec`, `asd_manuf_phy_desc`, `asd_manuf_phy_param`, `asd_ms_conn_map`, `asd_ctrla_phy_entry`, `asd_ctrla_phy_settings`, and `asd_ll_el`.

Important helpers include `asd_read_ocm_seg`, `asd_read_ocm_dir`, `asd_get_bios_chim`, `asd_hwi_check_ocm_access`, `asd_flash_getid`, `asd_find_flash_dir`, `asd_find_flash_de`, `asd_validate_ms`, `asd_ms_get_phy_params`, `asd_process_ms`, `asd_process_ctrl_a_user`, and `asd_process_ctrla_phy_settings`.

## Control Flow

OCM reading starts with `asd_read_ocm`, which checks whether BIOS initialized OCM. If not, `asd_hwi_check_ocm_access` clears pending PCI interrupt status and writes a default OCM directory. The code then reads the OCM directory, validates the `MO` signature and major version, finds the BIOS_CHIM entry, and records BIOS presence/build and unit-element metadata in `asd_ha->hw_prof`.

Flash reading starts with `asd_read_flash`. It locates the flash BAR and width with `asd_flash_getid`, resets the flash, scans for the Adaptec flash directory cookie, validates directory revision 2, processes the manufacturing sector, and then processes CTRL-A user settings.

Manufacturing-sector processing validates the `SM` signature/version and checksum, copies the base SAS address and PCBA serial number, reads PHY parameter records from a linked-list segment, and computes enabled/reported/hidden PHY counts. CTRL-A settings then fill per-PHY SAS addresses, min/max SAS/SATA link rates, and flags, with default settings used if the section is absent.

Flash writes call `asd_write_flash_seg`, which detects the flash method, erases affected sectors, resets the flash, programs bytes using method A or B unlock/program sequences, polls write status after each byte, and resets the flash again. Verification compares source bytes against mapped flash reads.

## Dependencies

This file depends on `aic94xx.h`, `aic94xx_reg.h`, and `aic94xx_sds.h`. It uses PCI config access, kernel allocation, delay functions, and MMIO helper functions such as `asd_read_reg_byte`, `asd_write_reg_byte`, `asd_read_reg_string`, `asd_write_ocm_byte`, and `asd_write_ocm_dword`.

It depends on flash directory and manufacturing-sector formats matching controller firmware/BIOS conventions. It also depends on `asd_ha->hw_prof` fields for BIOS, unit elements, flash metadata, SAS address, PCBA serial number, PHY descriptors, enabled PHY mask, and PHY counts.

## Integration Points

The adapter profile produced here is consumed by `aic94xx_seq.c` when initializing enabled link sequencers, DDB counts, SCB counts, per-PHY WWNs, and link-rate masks. `aic94xx_scb.c` also uses the profile to synthesize SATA attached SAS addresses and to build control-PHY speed masks.

The public flash helpers are exported through `aic94xx_sds.h` for firmware/BIOS update or diagnostic paths elsewhere in the driver.

## Risks

Flash programming is hardware-destructive if offsets, sector sizes, or detected methods are wrong. The erase loop operates sector by sector and byte programming does not appear to perform bounds checks against total flash size.

The linked-list parsing in manufacturing and CTRL-A sections trusts offsets from flash content. Corrupt flash can lead to invalid structures unless size and offset validation is sufficient at the caller boundary.

The checksum failure in `asd_validate_ms` is logged but does not force an error return, so corrupted manufacturing sectors may still be consumed.

Default profile generation can keep the driver working without flash sections, but it may enable PHYs or link-rate settings that do not match a board-specific layout.

## Test and Build Signals

Build signals include successful compilation against PCI, delay, allocation, register-helper, and hardware-profile definitions. Type mismatches around packed flash structures or endian conversions are important warnings.

Runtime signals include successful OCM directory validation or fallback initialization, BIOS/CHIM reporting, flash directory discovery, manufacturing-sector SAS address and PCBA serial logging, correct enabled PHY masks, and successful CTRL-A PHY settings extraction. Flash write validation should cover method A/B detection, sector erase status polling, byte programming, verify failure reporting, and reset-after-error behavior on real supported hardware or a register-level simulator.
