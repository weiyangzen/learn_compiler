# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/tonga_smumgr.c

## Purpose
This file implements the PowerPlay SMU manager for Tonga-class SMU 7.2 discrete GPUs. It starts SMU firmware, reads firmware header offsets, builds the SMC DPM table, programs graphics, memory, PCIe, media, fan, power-tune, and memory-controller timing data, and exposes the resulting hooks through `tonga_smu_funcs`.

## Important APIs/Data Structures
- `tonga_smu_funcs` is the integration vtable consumed by the generic PowerPlay SMU manager.
- `struct tonga_smumgr` stores the SMU7 common backend, `SMU72_Discrete_DpmTable`, ULV settings, power-tune fuses, and MC register tables.
- `tonga_start_smu`, `tonga_process_firmware_header`, `tonga_init_smc_table`, `tonga_update_sclk_threshold`, and `tonga_update_smc_table` are the main lifecycle and update entry points.
- Static lookup/default tables provide PowerTune defaults and clock-stretcher conversion data.

## Control Flow
Initialization allocates the Tonga backend, delegates common setup to `smu7_init`, then later starts firmware in protected or non-protected mode depending on SMU firmware mode. Header processing reads SMC SRAM offsets for the DPM table, soft registers, MC register table, fan table, ARB table, and firmware version. DPM table initialization zeroes local state, populates voltage tables, ULV, PCIe, graphics, memory, ACPI, VCE, ACP, UVD, boot, BAPM, clock stretcher, thermal GPIO, and VR configuration fields, converts host values to SMC byte order, then uploads the DPM block into SMC SRAM. Runtime updates patch UVD/VCE boot levels, low-SCLK interrupt threshold, memory timing, MC register tables, fan tables, and profile hysteresis/activity settings.

## Dependencies
The file depends on SMU7 helpers (`smu7_init`, firmware upload, SMC SRAM copy/read, messages), PowerPlay hardware manager state, ATOMBIOS helpers, CGS register access, ASIC register definitions for SMU/GMC/BIF/DCE, and PPTable data from `phm_ppt_v1_information`. It also relies on SMU72 firmware interface structures and endian conversion macros.

## Integration Points
The `pp_smumgr_func` table connects this implementation to generic power management. The hwmgr backend provides DPM tables, voltage-control mode, display timing, platform capability flags, and thermal policy. ATOMBIOS supplies PLL dividers, GPIO assignments, MC timing tables, and engine/DRAM timing programming. The SMC receives table uploads and feature updates via SMU7 mailbox messages and SRAM writes.

## Risks
The file performs many offset-based writes into packed firmware-owned structures, so layout drift between driver headers and firmware is high risk. Table counts must stay within SMU72 array limits. Endian conversion omissions can silently corrupt SMC data. Error handling is uneven: several helper results are asserted, while some update paths ignore subcall failures. MC register synthesis depends on VBIOS table validity and hardware memory type assumptions.

## Test/Build Signals
Build coverage should compile this file with the Tonga SMU7 PowerPlay path and matching SMU72 headers. Runtime smoke signals include successful SMU firmware start, nonzero firmware header offsets, DPM table upload success, fan table upload when microcode fan control is enabled, valid MC register table initialization, and DPM reported running through `FEATURE_STATUS.VOLTAGE_CONTROLLER_ON`.
