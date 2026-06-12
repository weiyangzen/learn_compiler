# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_hwmgr.c

## Purpose
`smu10_hwmgr.c` implements the SMU10/Raven-family PowerPlay hardware-manager backend. It manages backend allocation, clock table discovery, DPM forcing, display clock requests, GFXOFF, VCN/MMHUB/SDMA power gating, sensors, watermarks, power profiles, and fine-grain overdrive operations.

## Important APIs/data structures
- `smu10_init_function_pointers()` installs `smu10_hwmgr_funcs` and legacy `pptable_funcs`.
- `smu10_hwmgr_backend_init()` allocates `struct smu10_hwmgr`, initializes defaults, populates SMU clock tables, and enables overdrive sysfs support.
- `smu10_dpm_force_dpm_level()`, `smu10_force_clock_level()`, and `smu10_set_fine_grain_clk_vol()` implement clock forcing and manual fine-grain tuning.
- `smu10_get_clock_by_type_with_latency()`, `smu10_get_clock_by_type_with_voltage()`, and `smu10_emit_clock_levels()` provide sysfs/display-manager reporting.
- `smu10_read_sensor()` serves SCLK, MCLK/FCLK, temperature, VCN power state, and GPU load sensors.

## Control flow
Backend initialization allocates private state, sets default platform caps, fetches `DpmClocks_t` from the SMU or falls back to hardcoded clock-voltage tables, queries min/max GFX clocks, and initializes system/thermal defaults. Runtime operations mostly translate high-level `pp_hwmgr_func` calls into `smum_send_msg_to_smc*()` messages. DPM forcing maps AMD forced-level enums to hard min and soft max GFX/FCLK/SOCCLK/VCN requests. Fine-grain overdrive is gated by manual DPM mode, edits cached min/max values, and commits them to the SMU.

## Dependencies
This file depends on `processpptables.c` for generic PPTable entry enumeration, SMU message IDs from `rv_ppsmc.h`, SMU10 data types from `smu10_driver_if.h`, SOC15 register helpers, power/thermal register headers, amdgpu device feature flags, and SMC table-manager helpers. It uses the structures declared in `smu10_hwmgr.h`.

## Integration points
The `smu10_hwmgr_funcs` table is the central integration surface with the common PowerPlay hardware-manager framework. Display code calls clock-voltage and watermark hooks; sysfs paths call clock emit/force/overdrive hooks; power-gating paths call VCN, SDMA, MMHUB, and GFX hooks; sensor users call `read_sensor`.

## Risks
Many SMC message sends ignore return values, so failed firmware operations can leave cached state out of sync. `smu10_disable_gfx_off()` waits in a loop until GFX is on with no explicit timeout. Clock units vary between MHz, 10 kHz, and kHz, requiring careful conversions. The file contains hardcoded fallback clock tables and profile constants, so firmware changes can make behavior stale. Manual overdrive state depends on `fine_grain_enabled`, which is toggled by forced DPM level.

## Test/build signals
Build coverage should validate all `pp_hwmgr_func` assignments and SMU10 structure fields. Runtime validation should cover backend init/fini leak checks, SMU firmware versions below and above `0x1E3700`, each forced DPM level, manual overdrive edit/restore/commit, display clock requests, sensor reads with and without GPU busy support, and GFXOFF disable timeout behavior.
