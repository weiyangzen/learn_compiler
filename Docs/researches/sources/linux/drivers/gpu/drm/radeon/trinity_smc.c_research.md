# Research: sources/linux/drivers/gpu/drm/radeon/trinity_smc.c

## Purpose
`trinity_smc.c` provides a small SMC command wrapper layer for Trinity DPM. It translates driver requests into PPSMC messages, writes command arguments through SMC scratch registers, waits for SMC responses, and exposes a simple mutex protocol.

## Important APIs/Data Structures
- `trinity_notify_message_to_smu()` writes `SMC_MESSAGE_0`, polls `SMC_RESP_0`, and maps SMC error response values to `-EINVAL`.
- Public wrappers include `trinity_dpm_bapm_enable()`, `trinity_dpm_config()`, `trinity_dpm_force_state()`, `trinity_dpm_n_levels_disabled()`, `trinity_uvd_dpm_config()`, `trinity_dpm_no_forced_level()`, `trinity_dce_enable_voltage_adjustment()`, and `trinity_gfx_dynamic_mgpg_config()`.
- `trinity_acquire_mutex()` and `trinity_release_mutex()` coordinate SMC register access through `SMC_INT_REQ`.

## Control Flow
- Callers optionally write an argument to `SMU_SCRATCH0`, then call a wrapper that sends the corresponding `PPSMC_MSG_*`.
- `trinity_notify_message_to_smu()` waits up to `rdev->usec_timeout` microseconds for `SMC_RESP_0` to become nonzero.
- Response `1` is treated as success; `0xff` and `0xfe` are logged as handled/unknown message failures and returned as errors.
- Mutex acquisition writes request value `1` and polls until the low 16 bits indicate ownership; release writes `0`.

## Dependencies
- Includes `radeon.h`, `trinityd.h`, `trinity_dpm.h`, and `ppsmc.h`.
- Uses Radeon MMIO/SMC register macros `WREG32`, `RREG32`, and `WREG32_SMC`.
- Depends on PPSMC message IDs and Trinity register addresses.

## Integration Points
- Called by `trinity_dpm.c` during DPM enable/disable, forced-level changes, BAPM toggling, UVD DPM setup, DCE voltage policy, and dynamic graphics power-gating configuration.
- Uses SMC scratch registers as the parameter channel for firmware commands.

## Risks
- Timeout handling only checks response values after polling; an SMC that never responds can delay every call by `usec_timeout`.
- Only two explicit error response values are logged; other non-success values fall through as success in the current logic.
- Mutex acquisition has no error return, so callers cannot distinguish successful acquisition from timeout.

## Test/Build Signals
- Build signal is compilation with Trinity DPM enabled.
- Runtime signals are absence of `SMC failed to handle the message!` and `Unknown SMC message!` logs during DPM transitions.
- Hardware validation should exercise BAPM toggles, forced performance levels, UVD DPM, and display voltage-adjustment paths.
