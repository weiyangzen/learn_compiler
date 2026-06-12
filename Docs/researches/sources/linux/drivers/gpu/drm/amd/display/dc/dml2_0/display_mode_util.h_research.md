# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_util.h

## Purpose

`display_mode_util.h` declares utility functions used by the DML 2.0 core for format classification, arithmetic helpers, rounding, rotation/cursor helpers, debug printing, active plane/pipe counting, and pipe-to-plane mapping.

## Important APIs/Data Structures

- Math helpers include `dml_ceil()`, `dml_floor()`, `dml_min*()`, `dml_max*()`, `dml_log()`, `dml_log2()`, `dml_round()`, `dml_pow()`, and `dml_round_to_multiple()`.
- Format and geometry helpers include `dml_util_is_420()`, `dml_is_vertical_rotation()`, and `dml_get_cursor_bit_per_pixel()`.
- Debug dump APIs print RQ, DLG, TTU, policy, mode support, display config, SOC bounding box, SOC state, and clock config structures.
- Mapping helpers include `dml_get_num_active_planes()`, `dml_get_num_active_pipes()`, `dml_get_plane_idx()`, `dml_get_pipe_idx()`, and `dml_calc_pipe_plane_mapping()`.

## Control Flow

This header has no executable control flow. It exposes `__DML_DLL_EXPORT__` declarations after including the core DML structures and logging/assertion helpers.

## Dependencies

The file includes `display_mode_core_structs.h`, `cmntypes.h`, `dml_assert.h`, and `dml_logging.h`. Its declarations depend on register structs, display config structs, SOC structs, mode policy/support structs, and enums from the core structure header.

## Integration Points

The matching C file implements the declared helpers. DML support and programming code can use these helpers for consistent rounding behavior, fixed helper math, debug output, and physical-pipe mapping. The print functions are also integration points for diagnostic builds and validation tooling.

## Risks

Because the math helpers are DML-specific wrappers rather than standard-library calls, callers may assume IEEE/library behavior that the implementation does not provide. The mapping helpers depend on the DML fixed plane count and on `DPPPerSurface` being valid before they are called.

The debug print declarations expose many internals. If struct fields are renamed or removed, both this header and the implementation must be updated together.

## Test/Build Signals

Compile coverage should confirm every declaration has a matching definition in `display_mode_util.c`. Useful behavioral tests cover 4:2:0 detection, vertical rotation detection, rounding edge cases, active-plane/pipe counting, and pipe-plane mapping for single-DPP, multi-DPP, and empty-plane configurations.
