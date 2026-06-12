# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/legacy_dpm.h

## Purpose

`legacy_dpm.h` declares the common legacy DPM helper functions implemented in `legacy_dpm.c` and consumed by ASIC-specific legacy DPM implementations such as `kv_dpm.c`. It is the small public interface for debug printing, BIOS table parsing, thermal controller setup, VCE state lookup, power-state listing, clock recomputation, and thermal work handling.

## Important APIs/Data Structures

- `amdgpu_dpm_dbg_print_class_info()`, `amdgpu_dpm_dbg_print_cap_info()`, and `amdgpu_dpm_dbg_print_ps_status()` provide shared debug formatting for `struct amdgpu_ps`.
- `amdgpu_get_platform_caps()` and `amdgpu_parse_extended_power_table()` populate common DPM platform and dynamic-state data from ATOM PowerPlay tables.
- `amdgpu_free_extended_power_table()` releases allocations made by extended PowerPlay parsing.
- `amdgpu_add_thermal_controller()` interprets PowerPlay thermal controller data and updates fan/thermal fields.
- `amdgpu_get_vce_clock_state()` exposes parsed VCE clock states through a generic handle.
- `amdgpu_pm_print_power_states()` delegates debug printing of all parsed power states to the active ASIC callback.
- `amdgpu_legacy_dpm_compute_clocks()` triggers legacy DPM power-state selection and ASIC-specific transition execution.
- `amdgpu_dpm_thermal_work_handler()` is the workqueue handler scheduled by ASIC-specific thermal IRQ processing.

## Control Flow

The header declares callable steps used during the ASIC DPM lifecycle. Initialization normally calls platform and extended table parsers, then later prints parsed states if debug is enabled. Runtime display, thermal, media, or user-state changes call `amdgpu_legacy_dpm_compute_clocks()`, which dispatches through the installed `pp_funcs`. Thermal IRQ handlers schedule `amdgpu_dpm_thermal_work_handler()`.

## Dependencies

The declarations depend on AMDGPU core types such as `struct amdgpu_device`, `struct amdgpu_ps`, `struct amd_vce_state`, and `struct work_struct`. Including C files provide the broader AMDGPU and kernel headers that define these types.

## Integration Points

`kv_dpm.c` includes this header to reuse common parsing, printing, VCE lookup, thermal work, and clock computation. Other legacy DPM ASIC files can use the same interface while supplying their own `amd_pm_funcs`.

## Risks

- Because this is a narrow declaration header, most risk is interface drift: signature mismatches with `legacy_dpm.c` or callers will break builds.
- The header does not document ownership rules for parsed dynamic-state allocations; callers must pair successful parsing with `amdgpu_free_extended_power_table()`.
- The generic `void *handle` pattern used by VCE lookup and clock computation relies on callers passing `struct amdgpu_device *`.

## Test/Build Signals

Build coverage should catch prototype mismatches and missing type definitions. Runtime signals are indirect and come from users of the interface: successful Kaveri DPM init, parsed power-state debug output, VCE clock-state queries, and thermal work-driven state transitions.
