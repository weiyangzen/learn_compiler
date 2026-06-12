# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_hwmon.h

## Purpose
`ice_hwmon.h` provides the conditional interface for ICE hwmon support. It lets common ICE probe/remove code call temperature monitoring hooks regardless of whether hwmon support was compiled in.

## Important APIs/Data Structures
- With `CONFIG_ICE_HWMON`, declares `ice_hwmon_init(struct ice_pf *)` and `ice_hwmon_exit(struct ice_pf *)`.
- Without `CONFIG_ICE_HWMON`, provides static inline no-op stubs.
- The header defines no data structures.

## Control Flow
There is no runtime flow in the header. Conditional compilation selects real function declarations or no-op inline definitions.

## Dependencies
- Requires `struct ice_pf` to be visible to callers.
- Real implementations depend on Linux hwmon and ICE sensor AdminQ support.

## Integration Points
- Included by core ICE initialization and teardown code.
- Keeps hwmon support optional without adding `#ifdef CONFIG_ICE_HWMON` at every call site.

## Risks
- No-op stubs can make missing hwmon support look like successful initialization from higher-level code.
- Any signature drift between stubs and implementation would break builds under one configuration but not the other.

## Test/Build Signals
- Build both with and without `CONFIG_ICE_HWMON` to validate real declarations and stub paths.
- Runtime signal for the enabled path is presence of hwmon sysfs temperature attributes on supported devices.
