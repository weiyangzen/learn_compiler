# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c

## Purpose
`vangogh_ppt.c` implements the SMU PPT behavior for VanGogh APUs on the SMU11/11.5 family. It maps generic SMU messages, features, tables, workloads, and throttling bits to VanGogh firmware interfaces and provides the ASIC-specific callbacks for metrics, DPM tables, clocks, VCN/JPEG power gating, workload profiles, overdrive, watermarks, GFXOFF state, power limits, RLC state, and mode2 reset.

## Important APIs/Data Structures
- `vangogh_message_map`, `vangogh_feature_mask_map`, `vangogh_table_map`, and `vangogh_workload_map` are the core translation tables used by `smu_cmn` and `smu_v11_0_init_msg_ctl`.
- `vangogh_ppt_funcs` exposes the integration surface to the common SMU manager, combining VanGogh-specific callbacks with common SMU11 helpers.
- `vangogh_tables_init` allocates SMU tables for watermarks, DPM clocks, PM status logging, activity coefficients, metrics, GPU metrics cache, and local watermarks/clocks storage.
- Metrics paths support both legacy and newer `SmuMetrics_t` layouts and emit GPU metrics versions 2.2, 2.3, and 2.4 depending on firmware program/version.
- Clock and DPM helpers operate on `DpmClocks_t`, VanGogh UMD pstate constants, SMU feature bits, and cached min/max fields in `struct smu_context`.

## Control Flow
`vangogh_set_ppt_funcs` installs `vangogh_ppt_funcs`, map pointers, APU mode, driver interface version, and message control. Initialization through `vangogh_init_smc_tables` creates VanGogh-specific tables, DPM context, CPU core count, then delegates common SMU11 SMC-table allocation. Runtime sensor and metrics calls refresh the SMU metrics table and translate requested metrics into sysfs-compatible units. Clock listing and forcing derive DPM levels from `DpmClocks_t` and then issue SMU messages for hard-min and soft-max limits.

Performance-level changes update cached GFX/CPU limits, force or unforce FCLK/SOCCLK/VCN/DCLK levels, and send GFX and optional per-core CCLK messages. Watermark updates copy display clock ranges into `Watermarks_t`, mark the bitmap, and write the table only once when it first becomes valid. GFXOFF support enables firmware GFXOFF after SMU init, reports register/message-based status and counters, and records residency through `LogGfxOffResidency`.

## Dependencies
This file depends on SMU11 common helpers, VanGogh firmware interface headers, SMU 11.5 PPSMC/PMFW definitions, `smu_cmn`, SOC15 and GC register access, x86 CPU topology when available, and AMDGPU device state such as firmware version, power-gating flags, CU layout, S0ix state, and GFX counters. It assumes `smu_v11_0_fini_smc_tables` will release allocations made by both the common and VanGogh initialization paths.

## Integration Points
The common SMU manager enters this file through `vangogh_set_ppt_funcs`. Display code integrates through `set_watermarks_table` and `get_dpm_clock_table`; sysfs and hwmon paths use `emit_clk_levels`, `read_sensor`, `get_gpu_metrics`, `od_edit_dpm_table`, and power-limit callbacks; media blocks call VCN/JPEG power-gating callbacks; graphics reset and power code use `post_init`, `mode2_reset`, `notify_rlc_state`, and GFXOFF callbacks.

## Risks
- Firmware-version gates affect CPU clock control, metrics format, GPU metrics version, RLC notification, and power-limit commands; an incorrect threshold can expose unsupported messages or wrong structures.
- Some performance-level paths ignore return values from individual `vangogh_force_clk_levels` calls, so partial clock programming failure can be masked.
- DPM table indexing differs for memory/fabric clocks, and reverse ordering must remain consistent with firmware table layout.
- GFXOFF and active-WGP post-init logic depends on power-gating flags, CU counts, and registers; mistakes can disable power savings or request too few active WGPs.
- `vangogh_od_edit_dpm_table` logs an overflowed CPU core index but does not immediately return after that check, which is a notable validation risk.

## Test/Build Signals
Build signals are successful compilation against VanGogh driver interface definitions and `pptable_funcs` prototypes. Runtime signals include successful SMU table initialization, valid DPM clock sysfs output, sensor reads for GPU/VCN load, temperature, power, voltage, and CPU clocks, GPU metrics table generation for the active firmware version, working VCN/JPEG power transitions, GFXOFF status/residency counters, and accepted overdrive commits in manual mode.
