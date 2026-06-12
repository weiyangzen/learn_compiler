# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_0_ppt.c

## Purpose
This file implements the SMU 14.0.0/14.0.1-style APU PPT backend. It maps common SMU messages and features to firmware IDs, initializes APU table caches, reads metrics and sensors, manages display watermarks, exposes GPU metrics v3.0, supports mode2 reset, handles clock queries and forced levels for both single and dual VCN clock layouts, controls VPE/ISP/UMSCH-MM, configures MALL power gating on SMU 14.0.1, and binds all callbacks into `smu_context`.

## Important APIs and Data Structures
- `smu_v14_0_0_set_ppt_funcs(struct smu_context *smu)` is the exported binder. It installs `smu_v14_0_0_ppt_funcs`, feature/table maps, APU mode, the IP-version-specific driver interface version, and local message-control registers.
- `smu_v14_0_0_ppt_funcs` is the backend function table. It combines local callbacks with shared SMU 14 helpers from `smu_v14_0.c`.
- `smu_v14_0_0_message_map`, `smu_v14_0_0_feature_mask_map`, and `smu_v14_0_0_table_map` translate generic SMU concepts to firmware ABI entries.
- Firmware and cache structures include `SmuMetrics_t`, `DpmClocks_t`, `DpmClocks_t_v14_0_1`, `Watermarks_t`, `gpu_metrics_v3_0`, and `struct dpm_clocks`.
- `enum smu_mall_pg_config` describes whether MALL power gating is PMFW-controlled or driver-controlled always-on/always-off.

## Control Flow
Binding starts with `smu_v14_0_0_set_ppt_funcs`, which selects the driver interface version: `0x7` for MP1 14.0.0, 14.0.4, and 14.0.5, and `0x6` for MP1 14.0.1. It then initializes the message mailbox registers at C2PMSG 66, 82, and 90.

SMU table initialization allocates watermarks, DPM clocks, SMU metrics, and a cached `gpu_metrics_v3_0` driver table. Metrics reads call `smu_cmn_get_metrics_table` and translate `SmuMetrics_t` fields into sensor values and GPU metrics fields. Watermark setup copies reader and writer ranges into firmware rows and writes the watermarks table once.

Clock handling has split paths for SMU 14.0.1 versus other versions because the DPM clock table layout differs. Common helpers choose the right table layout, report DPM level counts, fetch per-level frequencies, compute ultimate min/max values, print sysfs clock levels, and apply forced soft min/max constraints. Performance-level handling computes ranges for GFX, FCLK, SOCCLK, VCLK/DCLK, and VCLK1/DCLK1 where available.

## Dependencies
The file depends on `smu_types.h`, AMDGPU SMU headers, `smu_v14_0.h`, SMU 14.0.0 firmware headers (`smu14_driver_if_v14_0_0.h`, `smu_v14_0_0_ppsmc.h`, `smu_v14_0_0_pmfw.h`), and `smu_cmn`. It also uses generic SMU 14 helpers from `smu_v14_0.c` for firmware status, VBIOS boot values, media power gating, GFXOFF, default DPM tables, and overdrive edits.

## Integration Points
- The SMU core uses the installed `pptable_funcs` to provide APU SMU 14 power-management behavior.
- Display integrates through `set_watermarks_table`.
- Media and multimedia schedulers integrate through VCN, JPEG, VPE, ISP, and UMSCH-MM power callbacks.
- User-visible surfaces include sensors, GPU metrics v3.0, pp_dpm clock levels, forced clock levels, manual SCLK overdrive through common SMU 14 OD editing, mode2 reset, and MALL power gating for relevant IP versions.

## Risks
- SMU 14.0.1 and 14.0.0 clock-table layouts differ; using the wrong layout can read invalid DPM counts or frequencies.
- `smu_v14_0_common_get_dpm_freq_by_index` and related helpers return success even when VCLK1/DCLK1 are ignored on non-14.0.1 paths, so callers can observe zero or stale output if they do not validate clock availability.
- Some sensor values are firmware-version-sensitive, such as GFX activity scaling after firmware version `0x5d4600`.
- Watermarks write only once after `WATERMARKS_LOADED`, so repeated display changes rely on outer state management.
- MALL power-gating messages are only sent for MP1 14.0.1; using this callback on other IP versions is intentionally a no-op.

## Test and Build Signals
- Build validation requires the SMU 14.0.0 firmware interface headers and common SMU 14 layer to compile and link together.
- Runtime signals include successful message-control initialization, matching driver interface version for MP1 IP version, allocated metrics/clocks/watermarks tables, valid `DPMCLOCKS` downloads, readable GPU metrics v3.0, sensor values with expected units, and successful VPE/ISP/UMSCH-MM messages.
- Hardware testing should cover MP1 14.0.0, 14.0.1, 14.0.4, and 14.0.5 paths, dual VCN clock reporting, MALL setup on 14.0.1, firmware-version-specific activity scaling, mode2 reset, watermarks, and performance-level transitions.
