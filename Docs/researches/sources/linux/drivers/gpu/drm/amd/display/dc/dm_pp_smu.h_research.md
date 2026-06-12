# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dm_pp_smu.h

## Purpose
This header defines the Display Core interface to PowerPlay/SMU services for display clocks, voltage requirements, watermarks, p-state handshaking, DPM clock tables, and SMU timeout notification.

## Important APIs/data structures
- `enum pp_smu_ver` selects interface families: unsupported, RV, NV, RN, VG, and max.
- `struct pp_smu` carries version plus opaque PP and DM handles.
- `enum pp_smu_status` standardizes result codes.
- Watermark structures include `pp_smu_wm_set_range` and `pp_smu_wm_range_sets`.
- Family-specific callback tables are `pp_smu_funcs_rv`, `pp_smu_funcs_nv`, `pp_smu_funcs_rn`, and `pp_smu_funcs_vgh`.
- `struct pp_smu_funcs` wraps a common context and a union of family-specific callback tables.
- DPM clock structures include `dpm_clock` and `dpm_clocks`.

## Control flow
This file only declares interfaces. At runtime, Display Core obtains or is given a populated callback table, selects behavior by SMU version/family, and invokes callbacks to set display count, hard minimum clocks, watermark ranges, voltage-by-frequency, p-state handshake support, or query clock tables.

## Dependencies
The header uses standard integer and boolean types and references no full DC structures. It is designed as a narrow ABI-like contract between DC and power-management code.

## Integration points
It integrates display mode validation and programming with SMU-managed clocks and power states. The NV interface supplies maximum sustainable display-related clocks and UCLK DPM states, while RN/VGH expose DPM clock tables. Watermark programming connects DML/DC bandwidth calculations to SMU firmware tables.

## Risks
Several structures are documented as copies of SMU firmware interface structures, so layout drift against firmware headers is a risk. Clock units differ by field and callback comments, with many callbacks taking MHz while some tables use kHz. The union-based family table requires users to select the correct member for `pp_smu.ver`.

## Test/build signals
Build signals include matching callback implementations for enabled ASIC families. Runtime signals include successful watermark transfer, correct hard-min clock requests, valid sustainable clock queries, p-state handshake toggling, DPM table reads, and timeout notification on supported families.
