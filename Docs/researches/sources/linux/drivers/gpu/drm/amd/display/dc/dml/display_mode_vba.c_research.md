# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/display_mode_vba.c

## Purpose
This file is the C implementation for the DML "VBA" mode-support and watermark state bridge. It translates `display_mode_lib` SOC/IP/pipe inputs into the large `mode_lib->vba` workbook-style state, invokes the configured DML validation/recalculation callbacks, and exposes many getter functions for calculated clocks, watermarks, delivery timings, MALL sizes, DET sizes, and per-pipe values.

The header comment explicitly frames the file as hardware-provided "HW gospel"; behavior is intentionally spreadsheet-like and not idiomatic kernel style.

## Important APIs/Data Structures
- `dml_get_voltage_level()` caches current SOC/IP/pipe inputs, decides whether recalculation is required, runs validation, caches debug margins, and returns `mode_lib->vba.VoltageLevel`.
- `dml_get_attr_func()` and `dml_get_pipe_attr_func()` generate many exported getters. The global getters return scalar VBA outputs after `recalculate_params()`. The pipe getters map `which_pipe` to `which_plane` through `mode_lib->vba.pipe_plane`.
- `get_total_immediate_flip_bytes()`, `get_total_immediate_flip_bw()`, `get_total_prefetch_bw()`, and `get_total_surface_size_in_mall_bytes()` aggregate selected VBA arrays across active planes or surfaces.
- `get_det_buffer_size_kbytes()` and `get_is_phantom_pipe()` expose per-pipe DET and MALL phantom-pipe decisions.
- `Calculate256BBlockSizes()`, `CalculateMinAndMaxPrefetchMode()`, `PixelClockAdjustmentForProgressiveToInterlaceUnit()`, and `CalculateWriteBackDISPCLK()` are standalone calculation helpers used by DML code and callers.
- `fetch_socbb_params()`, `fetch_ip_params()`, and `fetch_pipe_params()` are the central input-mapping routines from `mode_lib->soc`, `mode_lib->ip`, and cached `display_e2e_pipe_params_st[]` into `mode_lib->vba`.

## Control Flow
1. Getter entry points call `recalculate_params()` unless they are part of the explicit voltage-level path.
2. `recalculate_params()` compares current SOC/IP/pipe inputs against `mode_lib->vba` cached copies with `memcmp()`. If any differ, it refreshes cached copies and calls `mode_lib->funcs.recalculate(mode_lib)`.
3. `dml_get_voltage_level()` performs a similar cache check. If a recalculation is needed and DPPCLK is supplied, it calls `mode_lib->funcs.recalculate()`. Otherwise it directly runs `fetch_socbb_params()`, `fetch_ip_params()`, `fetch_pipe_params()`, and `PixelClockAdjustmentForProgressiveToInterlaceUnit()`. It then always calls `mode_lib->funcs.validate(mode_lib)`.
4. `fetch_pipe_params()` iterates cached pipes, collapses hsplit pipes into one active plane, copies source/destination/output/writeback/scaler/cursor fields into VBA arrays, resolves DCC/XFC/VM enablement, computes blending/timing masters by matching OTG instances, and checks PTE buffer mode constraints.
5. `ModeSupportAndSystemConfiguration()` sets the active voltage level and bandwidth values, refreshes SOC/IP/pipe fields, applies user clocks or voltage-state clocks, then checks the total DPP count.

## Dependencies
- Includes `display_mode_lib.h` for `struct display_mode_lib`, pipe structures, enums, callbacks, and `ASSERT`.
- Includes `display_mode_vba.h` for declarations and `vba_vars_st`.
- Includes `dml_inline_defs.h` for rounding, min/max, power, and logging wrappers.
- Uses `memcmp()` and `memcpy()` through kernel/common C includes provided transitively.
- Relies on `mode_lib->funcs.recalculate` and `mode_lib->funcs.validate`, which are integration callbacks outside this file.

## Integration Points
- This is a primary adapter between DC pipe descriptions and the DML validation/watermark engine.
- Consumers call the exported getter functions declared in `display_mode_vba.h` to retrieve calculated watermarks, bandwidths, timings, MALL state, and clock requirements.
- `fetch_pipe_params()` is sensitive to the shape of `display_e2e_pipe_params_st`; any change to source, destination, scaler, output, writeback, VM, MALL, or cursor fields may require updates here.
- RQ/DLG and other DML modules consume values computed or cached in `mode_lib->vba`, including block sizes, swath/DET fields, and timing outputs.

## Risks
- The cache invalidation uses raw `memcmp()` over complex pipe structures. Padding or uninitialized fields can trigger unnecessary recalculation or hide semantic equality problems.
- `fetch_pipe_params()` uses several arrays indexed by active planes, surfaces, and cached pipe indices. Hsplit and overlay paths make plane/pipe mapping easy to break.
- Some assertions are written after unsigned assignments, for example a `pipe_idx == -1` check after storing into an unsigned variable in `ModeSupportAndSystemConfiguration()`, making the check ineffective.
- Many calculations assume nonzero clocks, widths, ratios, and page sizes. Bad input can cause division by zero before assertions catch it.
- Several TODO comments document incomplete handling for audio layout, DCC luma/chroma rates, viewport stationarity, multistream variables, and recout width decisions.
- The comment above `recalculate_params()` says `memcmp()` is only safe despite "non-POD" wording, which is a maintenance warning around binary comparison.

## Test/Build Signals
- Build coverage should come from compiling the AMD DC DML objects with this source included.
- Runtime validation depends on `mode_lib->funcs.validate()` and the numerous `ASSERT()` checks in pipe mapping and timing assumptions.
- Useful focused tests would compare getter outputs before and after changing SOC/IP/pipe inputs, especially hsplit, overlays, interlace, DCC, VM, MALL, and writeback cases.
- Debug logging through `dml_print()` can expose DET buffer sizes and phantom-pipe decisions, but this file itself has no standalone unit tests.
