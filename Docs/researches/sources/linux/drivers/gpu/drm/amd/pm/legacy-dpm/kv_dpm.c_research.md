# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/kv_dpm.c

## Purpose

`kv_dpm.c` implements the legacy Dynamic Power Management path for AMD Kaveri-family APUs and related variants such as Kabini and Mullins. It owns the ASIC-specific policy and hardware programming that turns BIOS PowerPlay data into SMU DPM tables, manages graphics SCLK levels, handles NB DPM coordination, gates media/security/audio blocks, services thermal interrupts, and exposes the Kaveri implementation through `amd_pm_funcs` and `amd_ip_funcs`.

The file is the main integration point between generic legacy DPM state selection in `legacy_dpm.c`, Kaveri SMU mailbox/SRAM helpers in `kv_smc.c`, BIOS/ATOM power tables, and the kernel's AMDGPU IP block lifecycle.

## Important APIs/Data Structures

- `kv_dpm_init()` allocates `struct kv_power_info`, parses platform capabilities, extended power tables, integrated system info, and PowerPlay states, then enables Kaveri DPM policy.
- `kv_dpm_enable()` programs firmware offsets, graphics/media DPM tables, boot level, voltage scaling, ULV, DIDT/CAC, BAPM, and thermal interrupt thresholds before DPM is considered active.
- `kv_dpm_disable()` unwinds runtime DPM state, disables BAPM/CAC/DIDT/ULV/DPM, powers blocks back on, and resets current power state to boot.
- `kv_dpm_pre_set_power_state()`, `kv_dpm_set_power_state()`, and `kv_dpm_post_set_power_state()` are the Kaveri implementation of generic power-state transitions.
- `kv_populate_uvd_table()`, `kv_populate_vce_table()`, `kv_populate_samu_table()`, and `kv_populate_acp_table()` translate dependency tables into `SMU7_Fusion_DpmTable` level arrays.
- `kv_init_graphics_levels()`, `kv_set_valid_clock_range()`, `kv_calculate_ds_divider()`, `kv_calculate_nbps_level_settings()`, and `kv_calculate_dpm_settings()` derive enabled graphics levels and per-level metadata.
- `kv_dpm_powergate_uvd()`, `kv_dpm_powergate_vce()`, `kv_dpm_powergate_samu()`, and `kv_dpm_powergate_acp()` coordinate SMU DPM enablement and block-level power gating.
- `kv_dpm_read_sensor()` exposes SCLK and GPU temperature through `AMDGPU_PP_SENSOR_*`.
- `kv_dpm_irq_funcs`, `kv_dpm_ip_funcs`, `kv_smu_ip_block`, and `kv_dpm_funcs` wire the implementation into AMDGPU IRQ, IP block, and powerplay callback interfaces.

The central private state is `struct kv_power_info` from `kv_dpm.h`; each `struct amdgpu_ps` also carries a `struct kv_ps` private payload with Kaveri-specific levels.

## Control Flow

Early initialization (`kv_dpm_early_init`) installs `kv_dpm_funcs` and thermal IRQ handlers. Software init (`kv_dpm_sw_init`) registers thermal interrupt IDs, initializes default PM state fields, calls `kv_dpm_init()`, and sets current/requested state to the boot power state. Hardware init (`kv_dpm_hw_init`) calls `kv_dpm_setup_asic()`, enables DPM through `kv_dpm_enable()`, marks `adev->pm.dpm_enabled`, and immediately invokes `amdgpu_legacy_dpm_compute_clocks()`.

Power-state changes flow from `legacy_dpm.c` into `kv_dpm_pre_set_power_state()`, which copies and adjusts the requested state, then `kv_dpm_set_power_state()`, which updates BAPM, determines the valid graphics range, calculates divider/NB/display-watermark settings, uploads new tables, adjusts enabled SMU levels, updates VCE/ACP boot handling, and enables NB DPM where appropriate. `kv_dpm_post_set_power_state()` then promotes the requested state to current.

Thermal events arrive through IRQ source IDs 230 and 231. `kv_dpm_process_interrupt()` records direction and schedules `amdgpu_dpm_thermal_work_handler()` from the common layer, which may select thermal or user power states and re-run clock computation.

Suspend and resume cancel or restore thermal work and re-run the enable/disable sequence around the boot state. Late init gates unused ACP and SAMU blocks after DPM is enabled.

## Dependencies

- `kv_dpm.h` defines Kaveri private data structures, constants, and SMU helper prototypes.
- `kv_smc.c` provides `amdgpu_kv_notify_message_to_smu()`, `amdgpu_kv_send_msg_to_smc_with_parameter()`, `amdgpu_kv_copy_bytes_to_smc()`, and related SRAM access helpers.
- `legacy_dpm.h` exposes common debug, BIOS parsing, VCE-state, thermal-work, and clock-compute functions used here.
- `ppsmc.h` supplies firmware message IDs used for DPM, CAC, BAPM, ULV, media DPM, NB DPM, and power gating.
- ATOM BIOS structures and helpers supply PowerPlay, integrated system info, clock divider, fan, and thermal-controller data.
- Register macros from SMU/GCA/GFX headers drive direct register programming through `RREG32*` and `WREG32*`.

## Integration Points

This file publishes `kv_smu_ip_block` as an `AMD_IP_BLOCK_TYPE_SMC` implementation. It also assigns `adev->powerplay.pp_funcs` to `kv_dpm_funcs`, letting the generic PM code call into Kaveri-specific operations for state transitions, sensor reads, power gating, BAPM, VCE clock state queries, and debugfs performance output.

It consumes common legacy DPM parsing from `legacy_dpm.c`, then extends it by parsing Kaveri integrated system info and Kaveri/Sumo PowerPlay clock state records. SMU table writes use offsets discovered from the firmware header, so the DPM table layout must match `SMU7_Fusion_DpmTable`.

## Risks

- Many operations write direct hardware registers or SMU SRAM; incorrect offsets, endian handling, level counts, or masks can produce firmware failure or unstable clocks/voltages.
- Several paths assume BIOS tables are present and internally consistent. Missing boot states, empty mapping tables, unsupported IGP table revision, or invalid clock-array indexes can cause init failures or partially populated state.
- Media-block power gating has ordering constraints: SMU power on/off, DPM boot-level updates, and IP block gate/ungate operations must remain coordinated.
- Kaveri, Kabini, and Mullins branch differently for forcing levels and NB DPM; regressions in shared logic may affect only one ASIC family.
- Some features are disabled or fixed by policy (`enable_didt = false`, `caps_fps = false`), so future changes must account for dormant code paths.

## Test/Build Signals

Build-sensitive signals include prototypes from `kv_dpm.h`, `legacy_dpm.h`, SMU table field names, `amd_pm_funcs` member names, and register macro availability. Runtime validation should cover DPM init success messages, boot-state selection, thermal interrupt registration, sensor reads for `AMDGPU_PP_SENSOR_GFX_SCLK` and `AMDGPU_PP_SENSOR_GPU_TEMP`, and power-gating transitions for UVD/VCE plus ACP/SAMU where supported.

Useful negative signals are `dpm initialization failed`, SMU mailbox `-EINVAL` responses, `kv_* failed` error logs during `kv_dpm_enable()` or `kv_dpm_set_power_state()`, invalid DPM profile debugfs output, and thermal range errors.
