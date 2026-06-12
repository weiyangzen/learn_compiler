# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/polaris10_smumgr.c

## Purpose

This file implements the Polaris10-family PowerPlay SMU manager. It specializes the generic `smumgr` dispatch layer for SMU 7.4 discrete ASICs by starting the SMU firmware, initializing the SMU DPM table, uploading graphics/memory/link/media/fan/thermal/AVFS data, and providing runtime update hooks through `polaris10_smu_funcs`.

The implementation builds on the shared SMU7 SRAM/message helpers from `smu7_smumgr.c`, but owns the Polaris-specific table format (`SMU74_Discrete_DpmTable`), firmware header layout (`SMU74_Firmware_Header`), power-tune fuse content, AVFS setup, and profile-mode DPM edits.

## Important APIs/Data Structures

- `const struct pp_smumgr_func polaris10_smu_funcs`: the integration contract exported to the PowerPlay hardware manager. It wires initialization, SMU start, SMU7 messaging, firmware-header processing, DPM table population, thermal setup, AVFS enablement, MC register-table initialization, and runtime DPM profile updates.
- `struct polaris10_smumgr`: private backend state stored in `hwmgr->smu_backend`. It embeds `struct smu7_smumgr`, caches the full `SMU74_Discrete_DpmTable`, stores ULV and power-tune fuse data, SCLK range data, BIF SCLK levels, and the VBIOS-derived MC register table.
- `SMU74_Discrete_DpmTable`: central table populated in host memory and copied into SMC SRAM. It carries graphics, memory, PCIe, UVD, VCE, SAMU, ACPI, ULV, voltage, thermal, AVFS, and GPIO policy.
- `polaris10_power_tune_data_set_array`, `Range_Table`, `avfs_graphics_level_polaris10`, and `avfs_memory_level_polaris10`: built-in defaults used when VBIOS data is absent or AVFS/BTC setup needs known baseline levels.
- Firmware-header accessors such as `polaris10_process_firmware_header()`, `polaris10_get_offsetof()`, and `polaris10_get_mac_definition()` provide offsets and limits to consumers that are otherwise generic across SMU versions.

## Control Flow

Initialization starts at `polaris10_smu_init()`, which allocates `struct polaris10_smumgr`, assigns it to `hwmgr->smu_backend`, and delegates common buffer allocation to `smu7_init()`.

SMU start enters `polaris10_start_smu()`. If the SMU is not already running and the driver is not a VF, the code reads protection/security bits from SMC registers, then chooses `polaris10_start_smu_in_non_protection_mode()` or `polaris10_start_smu_in_protection_mode()`. Both paths upload the SMU firmware image through SMU7 helpers, manipulate reset/clock bits, and wait for firmware interrupt/status flags. After firmware start, `polaris10_avfs_event_mgr()` may install AVFS boot graphics/memory levels, optionally run power-virus setup for BTC, and send `PPSMC_MSG_PerformBtc`. The start path then reads the soft-register base from the firmware header and calls `smu7_request_smu_load_fw()` to build/load the remaining microcode table of contents.

Firmware-header processing is handled by `polaris10_process_firmware_header()`. It reads DPM table, soft-register, MC register table, fan table, ARB timing table, and firmware version offsets from SMC SRAM, then caches them into both Polaris and SMU7 backend fields.

The DPM-table path is centered on `polaris10_init_smc_table()`. It initializes power-tune defaults, voltage tables, system flags, ULV, PCIe link levels, graphics levels, memory levels, ACPI/VCE/SAMU/UVD levels, memory timing, boot levels, BAPM, zero-RPM, clock stretcher data, AVFS parameters, thermal GPIOs, VR configuration, BIF SCLK dividers, endian conversions, and finally copies the table into SMC SRAM. It then writes PM fuse data through `polaris10_populate_pm_fuses()`.

Runtime update hooks include `polaris10_update_smc_table()` for UVD/VCE/BIF boot-level or PCIe data, `polaris10_update_sclk_threshold()` for low-SCLK interrupt threshold and optional memory timing refresh, `polaris10_thermal_setup_fan_table()` for microcode fan control, `polaris10_thermal_avfs_enable()` for AVFS messages, and `polaris10_update_dpm_settings()` for profile-mode SCLK/MCLK activity and hysteresis updates.

## Dependencies

This file depends on SMU7 shared helpers (`smu7_read_smc_sram_dword()`, `smu7_copy_bytes_to_smc()`, `smu7_upload_smu_firmware_image()`, `smu7_request_smu_load_fw()`, `smu7_send_msg_to_smc*()`), PowerPlay hardware-manager state (`struct pp_hwmgr`, `struct smu7_hwmgr`, platform capability bits, profile settings), VBIOS/ATOM helpers (`atomctrl_get_*`, `atomctrl_set_*`), AMDGPU device/register accessors (`cgs_read/write_register`, `PHM_*`, `WREG/RREG`-style macros), and SMU 7.4 firmware interface headers (`smu74.h`, `smu74_discrete.h`, `smu7_ppsmc.h`).

It also consumes external table schemas such as `phm_ppt_v1_information`, clock-voltage dependency tables, voltage lookup tables, GPIO tables, and multimedia dependency tables from the loaded PowerPlay table.

## Integration Points

The primary integration point is `polaris10_smu_funcs`, which the ASIC-specific hardware manager assigns to `hwmgr->smumgr_funcs`. Generic callers in `smumgr.c` then reach these callbacks through wrappers such as `smum_init_smc_table()`, `smum_process_firmware_header()`, `smum_thermal_setup_fan_table()`, and `smum_update_dpm_settings()`.

The file integrates with the firmware loader via the SMU7 TOC path and with the rest of DPM management through cached table offsets in `struct smu7_smumgr`. It also writes directly into SMC SRAM for fine-grained profile updates, so it must stay consistent with the packed SMU74 table layout and endian conversion rules.

## Risks

- Many writes are direct SMC SRAM/register updates with hand-computed offsets. Layout drift in `SMU74_*` structs would corrupt firmware-visible state.
- Endian conversions are manual and field-specific; missing or double conversions can produce invalid DPM levels or voltage values.
- Several functions assume PowerPlay table substructures exist and are coherent, especially clock-voltage, CAC/DTP, multimedia, GPIO, and PCIe tables.
- The SMU start sequence depends on protected/non-protected mode register semantics and timing waits. Incorrect sequencing can leave firmware stuck or partially initialized.
- AVFS and clock-stretcher paths contain ASIC/revision-specific formulas and overrides; these are high-risk for regressions on Polaris variants.
- `polaris10_update_dpm_settings()` edits packed fields inside 32-bit SMC words; field offset or endian mistakes affect live profile switching.

## Test/Build Signals

Build coverage comes from compiling the AMDGPU PowerPlay SMU manager objects with this file and the SMU74/SMU7 headers. Useful runtime signals are successful SMU firmware start, successful `smu7_request_smu_load_fw()` completion, valid firmware header offsets, no `PP_ASSERT_WITH_CODE` failures while initializing the SMC table, and working DPM/fan/AVFS messages. Hardware validation should cover Polaris10/11/12 variants, VF vs non-VF paths, protected vs non-protected SMU firmware, GDDR5 memory timing, UVD/VCE transitions, profile-mode updates, and fan-control enablement.
