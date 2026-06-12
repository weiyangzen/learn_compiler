# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/amdgpu_smu.c

## Purpose

`amdgpu_smu.c` is the common SWSMU power-management implementation for AMDGPU. It owns the lifecycle of `struct smu_context`, selects the ASIC-specific `pptable_funcs`, initializes firmware/table state, wires SMU services into `amd_pm_funcs`, and coordinates runtime operations such as DPM level changes, power gating, power limits, fan control, display notifications, reset helpers, metrics, WBRF, and debugfs STB collection.

The file is intentionally a dispatch and policy layer rather than a firmware ABI definition. Most hardware-specific work is delegated through `smu->ppt_funcs`; this file enforces common preconditions, preserves user settings across suspend/resume, and translates generic AMDGPU/PP requests into SMU clock, table, feature, and message operations.

## Important APIs and Data Structures

- `smu_ip_funcs` exports the SMC IP block lifecycle: `early_init`, `sw_init`, `hw_init`, `late_init`, `hw_fini`, `sw_fini`, `suspend`, `resume`, and `late_fini`.
- `swsmu_pm_funcs` exports the power-management frontend used by sysfs, display core, reset paths, RAS, metrics, fan control, clock control, power profile control, and private-buffer queries.
- `smu_set_funcs()` maps MP1 IP versions to ASIC backends such as `navi10_set_ppt_funcs`, `arcturus_set_ppt_funcs`, `aldebaran_set_ppt_funcs`, `cyan_skillfish_set_ppt_funcs`, and later SMU v13/v14/v15 implementations.
- `smu_smc_table_sw_init()` and `smu_smc_table_sw_fini()` create and release SMU table contexts, power contexts, VRAM/GTT BOs, private memory pools, dummy read tables, and SMU I2C resources.
- `smu_smc_hw_setup()` performs the core firmware bring-up sequence: display count, driver/tool/memory-pool addresses, pptable setup and transfer, BTC, WBRF UCLK shadow, allowed feature masks, PCIe parameter updates, feature enablement, DPM table setup, thermal range setup, thermal alerts, display notification, deep-sleep DCEFCLK, and WBRF notifier setup.
- `smu_restore_dpm_user_profile()` restores saved user power limits, manual clock masks, fan mode/speed, and overdrive settings after suspend/resume.
- `smu_feature_cap_set()` and `smu_feature_cap_test()` expose common capability bits for link reset, SDMA reset, and VCN reset.

## Control Flow

The normal initialization flow begins in `smu_early_init()`, which allocates `smu_context`, sets defaults, installs `swsmu_pm_funcs`, selects `ppt_funcs`, and initializes microcode. `smu_sw_init()` initializes feature bookkeeping, work items, power-gate atomics, power profile state, SMC tables, VBIOS boot values, pptable microcode, IRQ handlers, and fan support flags.

`smu_hw_init()` starts the SMC engine, checks WBRF support, powers up APU media/GFX paths when required, initializes the allowed feature mask, runs `smu_smc_hw_setup()`, initializes max sustainable clocks, and marks DPM enabled. `smu_late_init()` performs post-init work, AC/DC notification, default OD setup, UMD state clocks, power-limit queries, unique ID/fan parameters, power-state completion, default DriverSmuConfig application, and user-profile restoration.

Shutdown and suspend paths reverse the runtime state. `smu_hw_fini()` gates media engines, clears `dpm_enabled`, calls `smu_smc_hw_cleanup()`, and may set MP1 unload state. `smu_smc_hw_cleanup()` unregisters WBRF, cancels work, disables thermal alert, cancels SW CTF work, and disables DPM features via `smu_disable_dpms()`. `smu_suspend()` additionally saves GFXOFF entry count and clears workload state; `smu_resume()` restarts SMC and re-runs hardware setup.

Runtime requests generally enter through `swsmu_pm_funcs`, check `smu->pm_enabled` and often `adev->pm.dpm_enabled`, translate common enums to SMU clock/profile/table concepts, and call the ASIC callback if present. Examples include `smu_force_performance_level()`, `smu_force_ppclk_levels()`, `smu_set_power_limit()`, `smu_set_fan_control_mode()`, `smu_read_sensor()`, and metrics accessors.

## Dependencies

This file depends on AMDGPU core objects (`amdgpu_device`, IP block registration, BO allocation, reset/runpm flags, VCN/JPEG state, RLC controls), powerplay/public PM interfaces (`amd_pm_funcs`, PP clock/profile enums, sensor IDs), display integration (`dm_pp_interface`, display clock and watermark requests), firmware loading paths, ACPI WBRF support, kernel workqueues, debugfs, and power supply state.

The most important internal dependency is `smu_internal.h` plus the backend `*_ppt.h` headers. They provide wrapper functions such as `smu_init_smc_tables`, `smu_write_pptable`, `smu_feature_set_allowed_mask`, and all ASIC-specific operations reached through `ppt_funcs`.

## Integration Points

- AMDGPU IP discovery uses `smu_v11_0_ip_block`, `smu_v12_0_ip_block`, `smu_v13_0_ip_block`, `smu_v14_0_ip_block`, and `smu_v15_0_ip_block`, all sharing `smu_ip_funcs`.
- Sysfs and powerplay nodes call through `swsmu_pm_funcs` for clock levels, PP tables, feature masks, fan control, overdrive editing, power profiles, power limits, and sensor data.
- Display code calls PM hooks for SCLK/MCLK, display configuration changes, watermarks, clock voltage requests, memory clock switching, active display count, deep sleep DCEFCLK, and max sustainable clocks.
- Reset/RAS callers use exported helpers such as `smu_mode1_reset`, `smu_link_reset`, `smu_reset_sdma`, `smu_reset_vcn`, `amdgpu_smu_ras_send_msg`, and `smu_get_ecc_info`.
- Debugfs exposes `amdgpu_smu_stb_dump` when STB is enabled and sized by the backend.

## Risks

The file contains many ASIC-version conditionals; adding or changing a backend can easily miss an exception in init, disable, reset, or custom-pptable paths. Most public operations depend on both `pm_enabled` and `dpm_enabled`, but a few reset or MP1-state operations intentionally bypass `dpm_enabled`; changing these guards can break suspend/reset.

User-profile restore state is delicate because fan PWM and RPM settings are mutually exclusive, clock dependencies suppress some manual clock restoration, and restore is skipped outside suspend. BO and table setup has staged allocation without a single cleanup unwind path at every intermediate failure, so new allocations should be paired carefully. Firmware ABI mismatches are delegated to backend version checks; this file assumes table sizes, message mappings, and feature bits are already correct for the selected backend.

## Test and Build Signals

Build coverage should compile the AMDGPU SWSMU objects with representative ASIC backends enabled, including debugfs and ACPI WBRF configurations. Useful runtime signals include successful `SMU is initialized successfully!` and `SMU is resumed successfully!` logs, no DPM setup or thermal alert errors, sysfs reads for clock levels/metrics/power limits, fan mode round trips, suspend/resume with restored manual settings, BACO/runpm reset paths, and STB debugfs reads when supported.
