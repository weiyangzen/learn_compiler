# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/legacy_dpm.c

## Purpose

`legacy_dpm.c` implements common support for AMDGPU's legacy DPM path. It parses shared BIOS PowerPlay and extended tables, records fan/thermal/controller and clock-voltage dependency data, prints DPM state diagnostics, chooses the best power state for current policy, invokes ASIC-specific `pp_funcs` callbacks, and handles deferred thermal state changes.

## Important APIs/Data Structures

- Debug helpers: `amdgpu_dpm_dbg_print_class_info()`, `amdgpu_dpm_dbg_print_cap_info()`, `amdgpu_dpm_dbg_print_ps_status()`, and `amdgpu_pm_print_power_states()`.
- BIOS parsing helpers: `amdgpu_get_platform_caps()` and `amdgpu_parse_extended_power_table()`.
- Cleanup: `amdgpu_free_extended_power_table()` frees dependency, leakage, PPM, PowerTune, and media clock tables allocated by parsing.
- Thermal integration: `amdgpu_add_thermal_controller()` reads the PowerPlay thermal controller, configures fan metadata, detects internal/external controller type, and may register an I2C client.
- VCE lookup: `amdgpu_get_vce_clock_state()` returns a parsed VCE state by index.
- State selection and transition: `amdgpu_dpm_pick_power_state()`, `amdgpu_dpm_change_power_state_locked()`, and `amdgpu_legacy_dpm_compute_clocks()`.
- Thermal work: `amdgpu_dpm_thermal_work_handler()` selects thermal or user state based on interrupt direction or temperature sensor read.

Dynamic state fields populated here include SCLK/MCLK voltage dependency tables, max clock-voltage limits, phase shedding limits, CAC leakage/TDP data, PPM data, and UVD/VCE/SAMU/ACP clock-voltage dependencies.

## Control Flow

ASIC-specific code calls `amdgpu_get_platform_caps()` and `amdgpu_parse_extended_power_table()` during DPM initialization, then parses ASIC-specific state arrays separately. Extended parsing walks ATOM PowerPlay table versions and optional offsets, allocating driver-owned arrays for each dependency table that exists.

At runtime, `amdgpu_legacy_dpm_compute_clocks()` refreshes display configuration when DC is disabled, then calls `amdgpu_dpm_change_power_state_locked()`. That function validates DPM availability, applies user-state overrides unless thermal or UVD activity is active, picks a requested state, optionally prints transition details, notifies display-configuration changes, runs ASIC-specific `pre_set_power_state`, checks whether current and requested states are equal, calls ASIC-specific `set_power_state`, then calls `post_set_power_state`. It finally reapplies user or thermal forced performance level.

Thermal work runs under `adev->pm.mutex`, reads the GPU temperature if possible, selects either `POWER_STATE_TYPE_INTERNAL_THERMAL` or the saved user state, updates `thermal_active`, and recomputes clocks.

## Dependencies

- Includes AMDGPU core, I2C, ATOM BIOS, PCIe, display, and internal DPM headers.
- Relies on ATOM PowerPlay table structures such as `ATOM_PPLIB_POWERPLAYTABLE*`, extended headers, dependency tables, fan tables, VCE/UVD/SAMU/ACP tables, PPM tables, and PowerTune tables.
- Calls ASIC-specific callbacks through `adev->powerplay.pp_funcs`; Kaveri supplies these from `kv_dpm.c`.
- Uses common kernel allocation/free helpers, I2C client registration, mutexes, and workqueues.

## Integration Points

`legacy_dpm.c` is the shared bridge between generic AMDGPU PM state and per-ASIC legacy DPM code. Kaveri uses its platform-cap parsing, extended table parsing, thermal controller detection, power-state printing, VCE clock-state lookup, clock recomputation, and thermal work handler. The file expects ASIC-specific code to provide state parsing, `check_state_equal`, `set_power_state`, `read_sensor`, and optional display/vblank/forced-level callbacks.

## Risks

- The parser trusts many BIOS offsets after checking table size/version gates. Bad firmware tables can cause failed allocation, invalid parsed clocks, or missing dependency data.
- Partial allocation failures can return early; cleanup must still free whatever was allocated during failed init.
- State fallback logic is policy-sensitive. UVD, thermal, battery, balanced, performance, and boot state selection can silently fall back to other states if a requested class is absent.
- `amdgpu_dpm_change_power_state_locked()` ignores the return value of `set_power_state` because the callback type is invoked without storing a result in this file; ASIC-specific failures may be visible only through logs or subsequent state.
- Thermal behavior depends on whether `read_sensor` succeeds; on failure it uses interrupt direction.

## Test/Build Signals

Compile signals include ATOM structure names, `amd_pm_funcs` callback signatures, DPM dynamic-state fields, and thermal type constants. Runtime signals include successful parsing of PowerPlay extended tables, correct fan/thermal controller log messages, power-state debug output when `amdgpu_dpm == 1`, correct VCE state selection, and thermal transitions that return from thermal state after temperature drops or high-to-low interrupts arrive.
