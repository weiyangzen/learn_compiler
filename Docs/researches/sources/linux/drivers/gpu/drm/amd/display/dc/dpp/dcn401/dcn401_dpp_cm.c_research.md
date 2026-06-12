# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_cm.c

## Purpose
This file implements DCN4.01 cursor-related color-management functions: cursor attributes, cursor enable position, optional cursor scale/bias, cursor CSC programming, and the public cursor matrix hook. It complements the top-level DCN4.01 DPP file by isolating cursor CM register programming.

## Important APIs and Data Structures
- Public APIs are `dpp401_set_cursor_attributes`, `dpp401_set_cursor_position`, `dpp401_set_optional_cursor_attributes`, and `dpp401_set_cursor_matrix`.
- Internal `dpp401_program_cursor_csc` programs the cursor matrix block using `struct color_matrices_reg` and entries from `dpp_input_csc_matrix`.
- Uses `struct dc_cursor_attributes`, `struct dc_cursor_position`, `struct dpp_cursor_attributes`, `struct dc_csc_transform`, and `enum dc_color_space`.
- The file also defines local scaler-related enums, but its active functions are cursor/CM focused.

## Control Flow
- Cursor attribute programming maps cursor color format and degamma flag to `CUR0_MODE`, expansion mode, and `CUR0_ROM_EN`; mono cursors get default black/white colors.
- Cursor position programming currently only toggles enable state and caches it in both position and attribute snapshots; size and memory-interface parameters are unused.
- Optional attributes write cursor floating-point bias/scale registers for G/Y and RB/CRCB channels and cache the values.
- Cursor CSC bypasses for RGB/unknown spaces. For YCbCr and later color spaces, it finds either a table entry or caller entry, chooses the inactive matrix set A/B from `CUR0_MATRIX_MODE_CURRENT`, programs coefficients, then selects that set.
- `dpp401_set_cursor_matrix` currently ignores caller matrix data and forces bypass by calling the helper with `COLOR_SPACE_UNKNOWN`.

## Dependencies
- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn401/dcn401_dpp.h`, `basics/conversion.h`, and `dcn10/dcn10_cm_common.h`.
- Depends on common input CSC matrices and color-matrix helper programming.
- Honors `dpp_base->cursor_offload` by avoiding direct cursor register writes when cursor programming is offloaded.

## Integration Points
- These functions are assigned in `dcn401_dpp_funcs` and reused by DCN4.2 vtables.
- The cursor state cache in `struct dpp` is updated for other display code paths that inspect current cursor settings.
- Cursor matrix hook integrates with generic DPP cursor CSC plumbing even though DCN4.01 currently forces bypass.

## Risks
- `dpp401_set_cursor_matrix` is a stub-like bypass; future callers expecting real cursor CSC will not get it.
- Cursor enable programming ignores width, height, and MI parameters, so any future hardware requirements for those inputs need explicit implementation.
- Double-buffered matrix set selection must match current hardware state if cursor CSC is enabled later.
- Offload paths rely on cache updates without register writes; divergence between offload and non-offload behavior can be subtle.

## Test and Build Signals
- Build catches missing cursor matrix register fields and helper prototypes.
- Runtime validation should cover cursor modes, mono color defaults, degamma flag, enable toggling, optional scale/bias, cursor offload, and matrix bypass.
- Diagnostic readbacks should inspect `CURSOR0_CONTROL`, `CUR0_MATRIX_MODE`, and FP scale/bias registers.
