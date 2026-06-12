# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/display_mode_enums.h

## Purpose
This header defines the enum vocabulary shared across the Display Mode Library. It names display formats, tiling modes, validation failure reasons, clock-change policies, output links, MALL modes, ODM modes, and other policy domains used by DML calculations.

## Important APIs/data structures
The file contains enum definitions only. Important groups include output encoder/format/rate/type enums, `source_format_class`, `dm_swizzle_mode`, line-buffer depth, voltage state, cursor bpp, `clock_change_support`, `dm_validation_status`, writeback config, `odm_combine_mode`, `odm_combine_policy`, immediate flip requirement, unbounded requesting policy, rotation angle, MALL modes, FCLK change support, and prefetch modes.

`dm_validation_status` is especially important because `display_mode_lib.c` maps many of its values to human-readable failure messages. Format enums are used by DCN32 request/DLG code to decide dual-plane handling, and ODM enums are used by DLG hblank placement and DCN35/DCN351 pipe population.

## Control flow
There is no executable flow. Control-flow impact comes from switch statements and comparisons in consumers: validation reports branch on `dm_validation_status`, register programming branches on source format and ODM mode, and power/clock policy branches on clock-change and MALL enums.

## Dependencies
This header is self-contained except for its include guard. It is included by `display_mode_structs.h`, `display_mode_lib.h`, and DCN-specific utility headers.

## Integration points
DML structs embed these enums as fields, so they are part of the C contract between resource translation, VBA validation, register generation, and logging. The numeric values are significant for serialized/debugged DML data and for alias entries such as `dm_mono_8 = dm_444_8`.

## Risks
Adding or reordering enum members can break switch coverage, debug message mapping, and any assumptions about numeric values. `dml_get_status_message` does not cover every `dm_validation_status` value defined here, so newly surfaced validation failures may print as unknown unless the mapping is updated.

## Test/build signals
Compilation catches missing enum names but not semantic value changes. Useful runtime signals include DML validation messages, source-format handling for dual-plane surfaces, ODM policy decisions, MALL/pstate decisions, and link-rate capability checks.
