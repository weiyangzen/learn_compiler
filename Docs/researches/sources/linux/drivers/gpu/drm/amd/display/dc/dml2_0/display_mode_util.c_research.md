# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_util.c

## Purpose

`display_mode_util.c` implements DML 2.0 utility helpers for math, format classification, debug printing, cursor/rotation interpretation, and pipe-to-plane mapping. It is support code for the mode support and mode programming layers rather than a standalone algorithm.

## Important APIs/Data Structures

- `dml_util_is_420()` classifies `dml_420_8` and `dml_420_10` as 4:2:0 and asserts on unknown formats.
- Math helpers implement DML-specific ceil/floor, min/max, approximate log/log2, integer exponentiation, round, and round-to-multiple behavior.
- `dml_print_*()` routines dump RQ, DLG, TTU, policy, mode support, display config, SOC bounding boxes, SOC states, and clock configs through `dml_print`.
- `dml_is_vertical_rotation()` identifies 90/270-degree rotations, including mirrored variants.
- `dml_get_cursor_bit_per_pixel()` maps cursor enum values to 2, 32, or 64 bits per pixel.
- `dml_get_num_active_planes()`, `dml_get_num_active_pipes()`, `dml_get_plane_idx()`, `dml_get_pipe_idx()`, and `dml_calc_pipe_plane_mapping()` derive plane/pipe counts and mappings from `dml_display_cfg_st`, `dml_hw_resource_st`, and `display_mode_lib_st`.

## Control Flow

The math path is mostly direct helper calls. `dml_min()` and `dml_max()` explicitly handle NaN-like values by returning the non-NaN operand. `dml_round()` ignores the `bankers_rounding` parameter and rounds half up using the file's ceil/floor helpers.

The print path is a sequence of structured dump functions. Higher-level dump functions iterate over planes or state/combine slots and print selected fields from nested DML structs.

The mapping path first counts active planes by nonzero `ViewportWidth`, counts active pipes by summing `DPPPerSurface` over active planes, and builds `pipe_plane[]` by assigning one entry per DPP used by each plane.

## Dependencies

The file includes `display_mode_util.h`, which brings in DML structs, logging, and assertions. It depends on `dml_print` for diagnostics and `ASSERT` for invalid enum, invalid plane, missing pipe, and zero-significance checks.

## Integration Points

These helpers are integrated by mode calculation code and by diagnostic tooling around DML. The print functions expose internal support and programming state for debugging. The mapping functions feed the physical-pipe to logical-plane relationship consumed by programming outputs and getters.

## Risks

The private `_log()` helper type-puns a `float` through an `int *`, which is sensitive to strict aliasing, float representation, and precision expectations. It is an approximation, not a full standard-library logarithm.

`dml_round()` ignores banker rounding even though the API exposes a parameter for it. Callers expecting banker's rounding will get half-up behavior.

`dml_calc_pipe_plane_mapping()` does not check that the total DPP count fits `__DML_NUM_PLANES__`; invalid `DPPPerSurface` values can overrun the caller-provided mapping array.

`dml_get_pipe_idx()` asserts if no pipe maps to the requested plane. In nonfatal assertion builds, the fallback `pipe_idx` value can be misleading.

## Test/Build Signals

Build signals include successful compilation against the register, display config, SOC, and policy structs. Runtime signals should include correct 4:2:0 classification, expected rounding for boundary values, stable debug dumps, and valid pipe-plane mapping for empty, single-pipe, multi-DPP, and maximum-plane configurations.
