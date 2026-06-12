# Research: sources/linux/drivers/gpu/drm/radeon/trinity_dpm.c

## Purpose
`trinity_dpm.c` implements Radeon dynamic power management for Trinity/Aruba-class APUs. It programs SCLK DPM levels, deep-sleep/shallow-sleep dividers, voltage IDs, NB P-state policy, UVD/VCE clock transitions, thermal throttling, and graphics clock/power-gating sequences.

## Important APIs/Data Structures
- Public entry points include `trinity_dpm_init()`, `trinity_dpm_fini()`, `trinity_dpm_enable()`, `trinity_dpm_late_enable()`, `trinity_dpm_disable()`, `trinity_dpm_pre_set_power_state()`, `trinity_dpm_set_power_state()`, `trinity_dpm_post_set_power_state()`, `trinity_dpm_force_performance_level()`, `trinity_dpm_get_current_sclk()`, `trinity_dpm_get_sclk()`, and display-change hooks.
- The file consumes `struct trinity_power_info`, `struct trinity_ps`, and `struct trinity_pl` from `trinity_dpm.h` through helper accessors `trinity_get_pi()` and `trinity_get_ps()`.
- Static tables such as `trinity_mgcg_shls_default`, `trinity_sysls_enable`, `trinity_sysls_disable`, and `trinity_override_mgpg_sequences` contain register-programming scripts for gating and power-gating sequences.
- BIOS/PowerPlay parsing uses local `union power_info`, `union pplib_clock_info`, `union pplib_power_state`, and `union igp_info` wrappers over ATOM BIOS tables.

## Control Flow
- Initialization parses PowerPlay and system-info tables, allocates/initializes DPM private state, constructs boot/thermal states, enables policy flags, and derives clock/voltage tables.
- Enabling DPM programs the boot state, SCLK DPM table, thermal limits, UVD/VCE clocks, auto thermal throttling, and clock/power gating, then calls SMC-facing helpers from `trinity_smc.c`.
- Power-state transitions update current/requested states, apply adjustment rules for display/UVD/VCE/NB/BAPM constraints, program hardware levels, and force/unforce levels as needed.
- Display configuration changes call pre-change helpers, update DCCAC/display watermarks, and adjust DCE voltage behavior.
- Shutdown disables SMC-managed DPM, clock/power gating, BAPM, and resets ASIC-facing state.

## Dependencies
- Includes `r600_dpm.h`, `radeon.h`, `radeon_asic.h`, `trinity_dpm.h`, `trinityd.h`, and `vce.h`.
- Relies on register access macros such as `RREG32`, `WREG32`, `WREG32_P`, `RREG32_SMC`, and `WREG32_SMC`, and on bitfield macros from `trinityd.h`.
- Calls shared Radeon DPM helpers for BIOS table access, clock/voltage mapping, UVD/VCE clock programming, and thermal handling.
- Uses SMC message wrappers declared in `trinity_dpm.h` and implemented in `trinity_smc.c`.

## Integration Points
- Integrated into the Radeon ASIC DPM function table for Trinity/Aruba devices.
- Coordinates with UVD and VCE blocks by setting video clocks and clock watermarks before/after engine-clock changes.
- Uses ATOM BIOS PowerPlay and integrated-system-info data as the authoritative source for supported levels, dividers, voltage indices, UMA/NB clocks, and UVD clock entries.
- Works with display management through display watermarks, voltage-drop-in-DCE policy, DCCAC values, and display-configuration-change hooks.

## Risks
- Register scripts are tightly coupled to hardware revisions; incorrect ordering can hang the SMC, clock tree, or graphics block.
- BIOS table parsing assumes table shapes and revision-specific fields; malformed or unexpected firmware data can produce invalid levels.
- UVD/VCE clock sequencing must be ordered around SCLK transitions to avoid video decode/encode instability.
- Thermal and NB P-state policies interact with forced-performance modes, display count, and BAPM flags, making regressions hard to isolate.

## Test/Build Signals
- Build coverage comes from compiling the Radeon DRM driver with Trinity DPM support enabled.
- Runtime signals include successful `trinity_dpm_init()`/`trinity_dpm_enable()` return paths, current SCLK debugfs output, power-state debug prints, and absence of SMC error messages.
- Meaningful hardware validation requires mode changes, UVD/VCE workloads, forced low/high performance levels, suspend/resume, and thermal throttling scenarios on Trinity-class hardware.
