# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0.c

## Purpose
This file is the shared SMU13 support layer for AMDGPU power management. It implements common firmware loading, PPTABLE discovery, SMU table allocation, VBIOS boot-value extraction, mailbox setup, feature and clock control, fan control, interrupts, DPM helpers, BACO, resets, PCIe parameter updates, UCLK/WBRF controls, and reusable OD/DPM routines. Chip-specific PPT files compose these helpers into their `pptable_funcs`.

## Important APIs/Data Structures
- Firmware/PPTABLE APIs: `smu_v13_0_init_microcode`, `smu_v13_0_fini_microcode`, `smu_v13_0_load_microcode`, `smu_v13_0_init_pptable_microcode`, `smu_v13_0_setup_pptable`, `smu_v13_0_get_pptable_from_firmware`.
- Table/power lifecycle: `smu_v13_0_init_smc_tables`, `smu_v13_0_fini_smc_tables`, `smu_v13_0_init_power`, `smu_v13_0_fini_power`.
- Boot and table-location helpers: `smu_v13_0_get_vbios_bootup_values`, `smu_v13_0_notify_memory_pool_location`, `smu_v13_0_set_driver_table_location`, `smu_v13_0_set_tool_table_location`.
- Feature/clock controls: `smu_v13_0_set_allowed_mask`, `smu_v13_0_system_features_control`, `smu_v13_0_gfx_off_control`, `smu_v13_0_set_soft_freq_limited_range`, `smu_v13_0_set_performance_level`, `smu_v13_0_set_single_dpm_table`.
- Sensor/thermal/fan paths: `smu_v13_0_enable_thermal_alert`, `smu_v13_0_disable_thermal_alert`, `smu_v13_0_get_gfx_vdd`, `smu_v13_0_set_fan_speed_pwm`, `smu_v13_0_set_fan_speed_rpm`, `smu_v13_0_set_fan_control_mode`.
- Interrupt handling: `smu_v13_0_register_irq_handler`, static `smu_v13_0_irq_funcs`, `smu_v13_0_irq_process`, and `smu_v13_0_interrupt_work`.
- Platform controls: VCN/JPEG power, BTC, GPO, deep sleep, GFX ULV, BACO/BAMACO, Mode1 reset, PCIe override, UCLK shadow, WBRF exclusion ranges, and custom-level reset.
- Shared decoded arrays: `link_width`, `pmfw_decoded_link_speed`, and `pmfw_decoded_link_width`.

## Control Flow
Initialization typically starts by requesting SMU firmware unless running as SR-IOV VF, then optionally registering firmware with PSP loading. Boot values are read from ATOM firmware tables, PPTABLE data is selected from VBIOS or firmware by `pp_table_id`, and shared table memory is allocated. Chip-specific setup then calls into common helpers to write table addresses, enable features, populate DPM tables, and expose metrics/sysfs operations.

DPM operations translate generic SMU clock types through chip-provided mapping tables, issue SMC messages for min/max/frequency-by-index queries, and write soft frequency limits. Performance-level forcing derives per-domain min/max values for high, low, auto, UMD profiles, and peak modes, then programs each supported clock domain. Media clock programming iterates VCN instances and skips harvested units.

Interrupt setup registers THM, SMUIO critical-temperature, and MP1 SMU-to-host sources. The process callback handles thermal high/low events, hardware critical temperature shutdown, AC/DC transitions, thermal throttling accounting/logging, and fan-abnormal/recovery CTF threshold changes. BACO control sends Enter/Exit or ArmD3 sequences and tracks state in `smu_baco_context`.

## Dependencies
- AMDGPU core and firmware infrastructure: `amdgpu.h`, `amdgpu_smu.h`, firmware request/release APIs, PSP firmware loading state, SR-IOV helpers.
- ATOM BIOS/firmware tables: `atomfirmware.h`, `amdgpu_atomfirmware.h`, `amdgpu_atombios.h`, `atom.h`.
- SMU common layer: `smu_cmn_*`, mapping lookup, table update/copy helpers, message control operations, feature-bit helpers.
- SOC15 register access and generated register headers for THM, MP, and SMUIO blocks.
- Linux kernel services: firmware, PCI, reboot/poweroff, mutexes, workqueues, allocation, timing.

## Integration Points
- Chip PPT files register many of these functions directly in `struct pptable_funcs`.
- The common mailbox initializer binds `smu_msg_v1_ops` to C2PMSG registers and chip-specific message maps.
- Display integration uses max sustainable clocks and display-change notifications.
- Runtime PM integrates through BACO/BAMACO and audio D3 PME paths.
- RAS/thermal integration uses interrupt registration, throttling counters, SW CTF delayed work, and critical shutdown.
- Wireless coexistence integrates through `smu_v13_0_set_wbrf_exclusion_ranges` and the `SMU_TABLE_WIFIBAND` update path.

## Risks
- Many paths assume chip-specific maps are installed; missing message/clock/table mappings produce `-EINVAL`, no-op behavior, or failed SMC calls.
- Firmware version and IP-version conditionals are critical; applying a helper to an unsupported SMU13 variant can program wrong registers or use unsupported messages.
- Table allocation and cleanup span shared and chip-specific allocations, so partial init failures need careful unwind ordering.
- Fan and thermal code writes hardware registers directly; unit conversion and threshold errors can affect cooling behavior.
- DPM level counts and fine-grained flags come from firmware and must be trusted but bounded by downstream table sizes.
- Mode1 reset deliberately sets `no_hw_access` after the SMC request; callers must avoid MMIO afterward.

## Test/Build Signals
- Build signal: this file depends on many generated register and SMU headers; missing mappings, enum names, or table fields fail compilation quickly.
- Firmware smoke signal: SMU firmware request succeeds, `smu_v13_0_check_fw_status` observes interrupts enabled, and SMC version checks pass.
- Runtime signals: `pp_dpm_*`, power limit, fan, GFXOFF, VCN/JPEG, BACO, and PCIe sysfs/debugfs operations succeed on supported hardware.
- Interrupt signals: thermal and AC/DC events are registered without errors and update counters/workqueues as expected.
- Negative signals: `Unsupported smu firmware version`, failed SMC message logs, invalid ATOM table revisions, or `-EOPNOTSUPP` on expected controls indicate map/firmware/IP mismatch.
