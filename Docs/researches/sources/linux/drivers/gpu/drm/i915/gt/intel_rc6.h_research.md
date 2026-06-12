# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_rc6.h

## Purpose
`intel_rc6.h` declares the public RC6 power-management API for GT code and debug/status users.

## Important APIs/Data Structures
- Lifecycle functions initialize, sanitize, enable, disable, and finish `struct intel_rc6`.
- `intel_rc6_unpark()` and `intel_rc6_park()` control busy/idle RC6 programming.
- Residency functions return ns/us values and print a selected residency counter.
- `intel_check_bios_c6_setup()` exposes cached BIOS C6-state validation.

## Control Flow
Callers initialize RC6 during GT setup, sanitize or disable it around reset/suspend, enable it once hardware state is ready, use park/unpark during GT idle transitions, and call fini during teardown.

## Dependencies
The header includes Linux types and forward-declares `enum intel_rc6_res_type`, `struct intel_rc6`, and `struct seq_file`. The concrete state lives in `intel_rc6_types.h`.

## Integration Points
GT PM and reset paths use this API. Debugfs/status code uses the residency query/print functions. Platform C6 policy uses `intel_check_bios_c6_setup()`.

## Risks
The API assumes the passed `struct intel_rc6` is embedded in a valid `struct intel_gt`; implementation uses `container_of()`. Calling residency functions before initialization returns zero or invalid values depending on support state.

## Test/Build Signals
Build coverage comes from GT PM, reset, and debug status users. Runtime validation includes RC6 state transitions and residency accounting.
