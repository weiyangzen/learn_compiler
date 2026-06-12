# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0.c

## Purpose
This file implements the common SMU 14 support layer shared by SMU 14 PPT backends. It handles firmware request/load/release, PPTABLE discovery, generic SMU table allocation, VBIOS boot value extraction, SMU table address notification, feature masks, GFXOFF, power limits, thermal and MP1 interrupts, DPM frequency controls, media power gating, deep sleep and ULV controls, BACO/BAMACO state, IMU GFX power-up, default DPM table download, overdrive SCLK edits, and thermal-alert registration.

## Important APIs and Data Structures
- Firmware lifecycle APIs: `smu_v14_0_init_microcode`, `smu_v14_0_load_microcode`, `smu_v14_0_fini_microcode`, and `smu_v14_0_init_pptable_microcode`.
- PPTABLE APIs: `smu_v14_0_setup_pptable`, `smu_v14_0_get_pptable_from_firmware`, and the internal VBIOS/firmware version-specific helpers.
- SMU table lifecycle APIs: `smu_v14_0_init_smc_tables`, `smu_v14_0_fini_smc_tables`, `smu_v14_0_init_power`, and `smu_v14_0_fini_power`.
- Runtime control APIs include `smu_v14_0_set_allowed_mask`, `smu_v14_0_system_features_control`, `smu_v14_0_get_current_power_limit`, `smu_v14_0_set_power_limit`, `smu_v14_0_get_dpm_ultimate_freq`, `smu_v14_0_set_soft_freq_limited_range`, `smu_v14_0_set_performance_level`, `smu_v14_0_set_single_dpm_table`, `smu_v14_0_set_vcn_enable`, and `smu_v14_0_set_jpeg_enable`.
- Important structures include `struct smu_context`, `struct smu_table_context`, `struct smu_14_0_dpm_context`, `struct smu_14_0_max_sustainable_clocks`, ATOM firmware table revisions, `struct amdgpu_irq_src`, and `struct smu_baco_context`.

## Control Flow
Firmware initialization requests the proper `amdgpu/smu_14_0_x.bin` or kicker firmware unless the device is an SR-IOV VF. If PSP loading is active, the firmware is registered as an AMDGPU ucode entry. Direct loading writes firmware dwords into MP1 SRAM, toggles reset, and polls firmware flags until interrupts are enabled.

PPTABLE setup chooses a table ID from the module parameter or VBIOS boot values. SR-IOV or table ID zero uses VBIOS unless emulation mode forces otherwise; nonzero IDs use firmware-embedded soft PPTABLE entries. Boot values are parsed from ATOM firmware info and SMU info tables, with multiple content revisions handled.

Runtime callbacks mostly translate common SMU requests into mapped SMU messages. Frequency control maps `enum smu_clk_type` to ASIC indices, packs clock IDs and values into SMU parameters, and sends soft or hard min/max messages. Performance levels compute clock ranges from DPM tables or pstate tables and apply them clock by clock. IRQ setup registers THM and MP1 interrupt IDs, programs thermal thresholds, handles fan-abnormal/fan-recovery context IDs, and schedules software CTF work.

## Dependencies
This file depends on Linux firmware, module, PCI, and reboot interfaces; AMDGPU core headers; ATOM firmware parsers; `smu_v14_0.h`; SOC15 common helpers; RAS; `smu_cmn`; and SMU 14 THM/MP register definitions. Firmware names are declared with `MODULE_FIRMWARE` for SMU 14.0.2, 14.0.3, and 14.0.3 kicker firmware.

## Integration Points
- SMU 14 PPT backend files call these common functions through their `pptable_funcs`.
- PSP firmware loading integrates through `adev->firmware.ucode` and `adev->firmware.fw_size`.
- VBIOS integration uses ATOM master data tables for `firmwareinfo`, `smu_info`, and `powerplayinfo`.
- Runtime AMDGPU interfaces consume these helpers for sysfs performance levels, clock constraints, power caps, thermal IRQs, VCN/JPEG power gating, BACO, and runtime power management.

## Risks
- Firmware header version handling is strict; unsupported soft PPTABLE header minor versions fail setup.
- Direct MP1 firmware loading depends on register writes and timeout polling, so register selection for APU versus dGPU must be correct.
- SMU table allocation assumes PPTABLE and combo table sizes were initialized by the PPT backend before `smu_v14_0_init_smc_tables` runs.
- Thermal IRQ programming writes hardware thresholds derived from `smu->thermal_range`; bad range values can suppress or over-trigger alerts.
- Some media power-gating paths differ for APU and dGPU and for harvested instances, making instance and IP-version validation important.

## Test and Build Signals
- Build signals include successful compilation with SMU 14 register headers and correct linkage to PPT backends from the SMU 14 Makefile.
- Runtime signals include firmware request success, firmware interrupt-enabled status, PPTABLE source messages, populated boot values, valid SMU table allocation, working power-limit queries, DPM level reads, thermal IRQ registration, and successful VCN/JPEG power-gate commands.
- Hardware validation should cover PSP and non-PSP firmware loading, SR-IOV VF bypasses, VBIOS versus firmware PPTABLE selection, BACO enter/exit, thermal events, manual SCLK OD, and performance-level transitions.
