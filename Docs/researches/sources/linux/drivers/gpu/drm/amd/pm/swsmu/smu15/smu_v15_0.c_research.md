# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0.c

## Purpose

This file provides common SMU 15.0 services shared by SMU15 PPT implementations. It covers firmware request/loading, PPT retrieval from firmware or VBIOS, common SMC table allocation/finalization, power context allocation, VBIOS boot values, table-location notifications, allowed feature masks, clock and power limit messages, IRQ/thermal alert registration, reset-event waiting, DPM table queries, performance levels, media block power control, deep sleep/ULV toggles, BACO/BAMACO state transitions, GFX IMU power-up, and generic manual overdrive for fine-grained GFX clock limits.

## Important APIs and Data Structures

Exported functions include `smu_v15_0_init_microcode`, `smu_v15_0_fini_microcode`, `smu_v15_0_load_microcode`, `smu_v15_0_init_pptable_microcode`, `smu_v15_0_check_fw_status`, `smu_v15_0_get_pptable_from_firmware`, `smu_v15_0_setup_pptable`, `smu_v15_0_init_smc_tables`, `smu_v15_0_fini_smc_tables`, `smu_v15_0_init_power`, `smu_v15_0_fini_power`, `smu_v15_0_get_vbios_bootup_values`, `smu_v15_0_notify_memory_pool_location`, `smu_v15_0_set_driver_table_location`, `smu_v15_0_set_tool_table_location`, `smu_v15_0_set_allowed_mask`, `smu_v15_0_gfx_off_control`, `smu_v15_0_system_features_control`, `smu_v15_0_get_current_power_limit`, `smu_v15_0_set_power_limit`, `smu_v15_0_register_irq_handler`, `smu_v15_0_wait_for_event`, `smu_v15_0_get_dpm_ultimate_freq`, `smu_v15_0_set_soft_freq_limited_range`, `smu_v15_0_set_hard_freq_limited_range`, `smu_v15_0_set_performance_level`, `smu_v15_0_set_single_dpm_table`, `smu_v15_0_set_vcn_enable`, `smu_v15_0_set_jpeg_enable`, `smu_v15_0_run_btc`, `smu_v15_0_deep_sleep_control`, BACO helpers, `smu_v15_0_set_gfx_power_up_by_imu`, `smu_v15_0_od_edit_dpm_table`, and thermal alert enable/disable.

The file centers on `struct smu_context` and its nested `smu_table`, `smu_dpm`, `smu_power`, `smu_feature`, `msg_ctl`, and `smu_baco` members. It allocates or reads `struct smu_15_0_dpm_context`, `struct smu_15_0_max_sustainable_clocks`, common SMU tables, `struct amdgpu_firmware_info`, SMC firmware headers, ATOM firmware info tables, `struct smu_msg_args`, and `struct amdgpu_irq_src`.

## Control Flow

Firmware bring-up requests the IP-version-derived `amdgpu/<prefix>.bin`, records the SMU firmware version, and, for PSP firmware loading, registers the SMC ucode in `adev->firmware.ucode`. Non-PSP loading writes firmware dwords into MP1 SRAM and polls firmware flags for interrupt enablement.

PPT setup chooses a PPT ID from the module parameter or boot values. SR-IOV VFs and zero PPT IDs use VBIOS-provided tables outside emulation mode; otherwise the table is selected from firmware header v2.0 or v2.1 data. Separate PPT microcode setup can expose a selected PPT as PSP ucode when SCPM is enabled.

Common SMC-table init allocates `driver_pptable`, max sustainable clocks, optional overdrive table snapshots, and `combo_pptable`. Finalization frees those allocations plus shared ECC, metrics, watermarks, and DPM context pointers. Power init/fini separately allocates `smu_power.power_context`.

Boot-value extraction reads ATOM `firmwareinfo` revisions 3.1 through 3.4, then optionally reads `smu_info` revisions 3.6 or 4.0 to fill SOC, DCEF, VCLK, DCLK, and FCLK boot clocks. Table-location calls send low/high GPU addresses for driver, tool, and memory-pool tables to PMFW.

Runtime controls translate common enums to firmware IDs and send SMU messages. Clock-limit helpers encode clock ID and frequency into message parameters. Performance-level control computes min/max ranges from cached DPM tables and `pstate_table`, then applies soft limits for GFX, UCLK, SOC, VCLK, DCLK, and FCLK. Media helpers power VCN/JPEG instances only when not harvested. Deep sleep iterates supported feature bits and toggles each one.

Power and reset flows use SMU messages for current/default PPT, setting PPT, reset complete recovery, mode-independent DPM table reads, BTC, GPO, GFX IMU, and manual OD commit. IRQ functions program MP1 software interrupt registers, acknowledge thermal events, and wire `amdgpu_irq_add_id` for MP1 thermal alert delivery.

## Dependencies

This file depends on AMDGPU firmware loading, ATOM BIOS helpers, SOC15 register access, MP1 and THM register headers, RAS helpers, SMU common messaging, and common SMU type/mapping utilities. It uses Linux firmware, module, PCI, and reboot headers.

Firmware structure handling depends on `smc_firmware_header_v1_0`, v2.0/v2.1 PPT header layouts, and ATOM table revisions. Runtime messaging depends on each PPT implementation having initialized `smu->msg_ctl`, `smu->clock_map`, `smu->pwr_src_map`, and `smu->feature_map` before common helpers are called.

## Integration Points

SMU15 PPT files call these helpers from their `pptable_funcs` callbacks instead of duplicating firmware, table, clock, BACO, IRQ, and power-control behavior. The file integrates with PSP firmware loading through `adev->firmware.ucode`, with VBIOS through ATOM data tables, with sysfs/performance-level controls through DPM and OD callbacks, with runtime PM through BACO/BAMACO, and with interrupt handling through `amdgpu_irq_add_id`.

It is also the shared foundation for table-address setup: PPT implementations can allocate tables in their own shape but reuse `set_driver_table_location`, `set_tool_table_location`, and `notify_memory_pool_location`.

## Risks

Several paths are firmware-version and platform-mode sensitive. Unsupported firmware header versions, missing PPT IDs, SR-IOV routing, and emulation mode can all alter PPT selection. `smu_v15_0_load_microcode()` only assigns `mp1_fw_flags` inside the APU branch before testing it, so non-APU behavior depends on surrounding assumptions.

Common DPM/performance functions assume PPT-specific code has populated DPM tables and mappings correctly. Wrong mappings can send valid-looking messages to the wrong firmware IDs. Manual OD only permits GFX hard-min and soft-max changes in manual mode and relies on defaults being initialized before user writes.

Table allocation/finalization is shared but PPT implementations may allocate additional driver tables or caches; finalizers must be paired correctly to avoid leaks or double-frees. IRQ register programming has separate APU and non-APU register paths, so IP-version mismatch can mask or miss interrupts.

## Test and Build Signals

Compile-time signals include successful inclusion of firmware header types, ATOM table types, register symbols, and all SMU common helpers. Link-time signals include all exported `smu_v15_0_*` helpers resolving from SMU15 PPT files.

Runtime validation should cover firmware request/release, PSP and non-PSP load paths where applicable, VBIOS versus firmware PPT selection, boot-value extraction across ATOM revisions, SMC table allocation/finalization, power-context init/fini, table-location messages, feature-mask programming, PPT read/write, DPM ultimate-frequency reads, performance-level transitions, manual OD edit/commit/restore, VCN/JPEG power toggles, thermal IRQ enable/disable, reset-complete waiting, BACO enter/exit, and SR-IOV no-op paths.
