# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb_cm.c

## Purpose
This file implements DCN3.0 DWB color-management programming: output gamma LUT programming, transfer-function conversion, gamut remap matrices, and HDR multiplier writes.

## Important APIs/Data Structures
Public APIs are `dwb3_ogam_set_input_transfer_func`, `dwb3_set_gamut_remap`, and `dwb3_program_hdr_mult`. Internal helpers manage OGAM register metadata, RAM A/B programming, LUT selection, PWL writes, and gamut matrix programming.

## Control Flow
For OGAM, the code translates a `dc_transfer_func` into `pwl_params`, chooses the inactive LUT RAM based on current hardware state, configures host LUT writes, programs region metadata and PWL entries, then switches selection to the newly programmed RAM. For gamut remap, it bypasses non-software adjustments or converts a 12-entry fixed-point matrix and alternates between coefficient RAM A and B. HDR multiplier is a direct register update.

## Dependencies
It depends on `reg_helper`, fixed-point/conversion helpers, `resource.h`, `dwb.h`, `dcn30_dwb.h`, `dcn30_cm_common.h`, and DCN10 CM helper definitions.

## Integration Points
`dcn30_dwb.c` calls these routines during enable and update. Common CM helpers perform PWL conversion and register programming once this file supplies DCN3 register metadata.

## Risks
OGAM programming allocates temporary LUT storage and returns false on null/empty inputs. RAM A/B alternation relies on current-mode readback. Matrix coefficient format and selected RAM must match hardware expectations.

## Test/Build Signals
Validate OGAM bypass, null transfer functions, RAM switching, equal-RGB and per-channel LUT writes, SW gamut remap matrix conversion, bypass modes, and HDR multiplier register values.
