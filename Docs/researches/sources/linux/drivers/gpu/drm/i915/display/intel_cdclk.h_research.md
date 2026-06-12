# Research: sources/linux/drivers/gpu/drm/i915/display/intel_cdclk.h

## Purpose
`intel_cdclk.h` declares the public CDCLK/RAWCLK interface and the shared `intel_cdclk_config` structure. It lets other display subsystems query clock state, participate in atomic CDCLK validation, force or update minimums, and program clock changes during commit.

## Important APIs and Data Structures
- `struct intel_cdclk_config` stores `cdclk`, `vco`, `ref`, `bypass`, `voltage_level`, and Xe2LPD+ `joined_mbus`.
- Lifecycle APIs include `intel_cdclk_init_hw()`, `intel_cdclk_uninit_hw()`, `intel_init_cdclk_hooks()`, `intel_cdclk_init()`, `intel_cdclk_read_hw()`, `intel_update_cdclk()`, and `intel_update_max_cdclk()`.
- Atomic APIs include `intel_cdclk_atomic_check()`, `intel_atomic_get_cdclk_state()`, `intel_cdclk_state_set_joined_mbus()`, `intel_cdclk_update_dbuf_bw_min_cdclk()`, and pre/post plane update hooks.
- Query helpers include `intel_cdclk_logical()`, `intel_cdclk_actual()`, `intel_cdclk_actual_voltage_level()`, `intel_cdclk_min_cdclk()`, `intel_cdclk_pmdemand_needs_update()`, `intel_mdclk_cdclk_ratio()`, and prefill/min-CDCLK helpers.

## Control Flow
Display initialization selects hooks, initializes the global object, reads/sanitizes hardware, and computes maximum clock values. Atomic code obtains the CDCLK global state, updates minimum requirements, runs `intel_cdclk_atomic_check()`, and then invokes pre/post plane update functions during commit. Other subsystems query the resulting state through the accessors.

## Dependencies
The header depends on `<linux/types.h>` and forward declarations for display, atomic, CRTC, and CDCLK state types. The `to_intel_cdclk_state()` and old/new state macros depend on global object accessors and `to_intel_display()` from surrounding display code.

## Integration Points
This header is used by modeset, DBUF bandwidth, PM Demand, CRTC, plane, and debugfs code. It is the contract between CDCLK internals and external contributors to minimum clock demand, including DBUF and prefill calculations.

## Risks
`struct intel_cdclk_config` fields are not uniformly meaningful on all platforms: `joined_mbus` is Xe2LPD+, voltage readout can be assumed rather than hardware-read, and `bypass`/`vco` semantics vary by generation. Callers must use the proper atomic old/new/get helpers and avoid mutating global state without locking or serialization.

## Test and Build Signals
Build failures reveal API signature drift or missing global-object helpers. Runtime validation is indirect through successful atomic modesets, DBUF minimum updates, PM Demand update detection, rawclk readout, debugfs registration, and prefill/min-CDCLK calculations.
