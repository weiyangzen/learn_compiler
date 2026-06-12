# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/kv_dpm.h

## Purpose

`kv_dpm.h` defines the Kaveri legacy DPM private model shared by `kv_dpm.c` and `kv_smc.c`. It provides constants for SMU level counts, Kaveri/Sumo voltage and SCLK mapping tables, Northbridge P-state data, per-power-level metadata, aggregate Kaveri DPM runtime state, thermal limits, and prototypes for Kaveri SMU communication helpers.

## Important APIs/Data Structures

- `struct kv_pl` represents one Kaveri power level: SCLK, voltage index, deep-sleep and slow-sleep divider indexes, NB policy flags, and display/VCE watermarks.
- `struct kv_ps` is the Kaveri private payload attached to an `amdgpu_ps`. It stores up to `SUMO_MAX_HARDWARE_POWERLEVELS` `kv_pl` levels plus DFS bypass and NB P-state programming fields.
- `struct kv_sys_info` caches integrated system info from BIOS, including boot clocks, NB DPM support, NB P-state memory/N clocks, voltage mappings, thermal HTC limits, and UMA channel count.
- `struct kv_power_info` is the main private state for the Kaveri DPM implementation. It includes policy flags, capability flags, SMU SRAM offsets, graphics/media DPM tables, boot/current/requested power states, power-gating state, thermal/FPS thresholds, BAPM/CAC/DIDT status, and firmware table level counts.
- `struct sumo_vid_mapping_table` and `struct sumo_sclk_voltage_mapping_table` preserve legacy BIOS mappings between supported SCLK frequencies and two-bit/seven-bit voltage identifiers.
- `enum kv_pt_config_reg_type` and `struct kv_pt_config_reg` describe register programming sequences for MMR, SMC indirect, DIDT indirect, and cached writes.
- Public SMU helper prototypes include `amdgpu_kv_notify_message_to_smu()`, `amdgpu_kv_dpm_get_enable_mask()`, `amdgpu_kv_send_msg_to_smc_with_parameter()`, `amdgpu_kv_read_smc_sram_dword()`, `amdgpu_kv_smc_dpm_enable()`, `amdgpu_kv_smc_bapm_enable()`, and `amdgpu_kv_copy_bytes_to_smc()`.

## Control Flow

The header does not execute control flow itself, but it defines the state carried through the Kaveri lifecycle. `kv_dpm_init()` allocates `kv_power_info`, fills `kv_sys_info`, creates `kv_ps` objects for BIOS states, and configures capability fields. Runtime transitions copy `current_rps/current_ps` and `requested_rps/requested_ps` inside `kv_power_info`, while SMU programming functions populate `graphics_level`, `uvd_level`, `vce_level`, `acp_level`, and `samu_level` arrays before writing them to firmware.

## Dependencies

- Includes `smu7_fusion.h` for `SMU7_Fusion_*` table structures and level array types.
- Includes `ppsmc.h` for the `PPSMC_Msg` type used in SMU helper prototypes.
- Relies on AMDGPU core types such as `struct amdgpu_device` and `struct amdgpu_ps`, which are included by C files before this header or through broader driver headers.

## Integration Points

`kv_dpm.c` consumes almost every structure in this header to build DPM policy and firmware tables. `kv_smc.c` implements the SMU helper prototypes. `ppsmc.h` and SMU7 fusion table definitions establish the firmware-facing ABI that these structures ultimately drive.

The `KV_TEMP_RANGE_MIN` and `KV_TEMP_RANGE_MAX` macros are used by the thermal IRQ enable path in `kv_dpm.c`, while level-count macros constrain loops that populate SMU graphics, media, ACP, and SAMU DPM entries.

## Risks

- `kv_power_info` mixes persistent capabilities, transient state, firmware table images, and copied current/requested states; incorrect initialization order can leave fields stale or inconsistent.
- Several arrays have hardware-defined limits. Any code that indexes beyond `SUMO_MAX_HARDWARE_POWERLEVELS`, `SMU__NUM_SCLK_DPM_STATE`, or media level limits risks memory corruption or invalid firmware table writes.
- Voltage identifiers are represented in multiple formats. Misusing two-bit, seven-bit, and converted millivolt-like values can produce incorrect voltage programming.
- The header exposes SMU helpers but only `kv_smc.c` implements them, so prototype drift breaks the C-file boundary.

## Test/Build Signals

Compile coverage should catch mismatches with `SMU7_Fusion_*` type names, `PPSMC_Msg`, and `amdgpu_*` type declarations. Runtime signals are indirect: successful Kaveri DPM init indicates the structures are sized and populated enough for BIOS parsing and SMU table upload, while failures in graphics/media table upload often point back to level counts, offsets, or table fields defined here.
