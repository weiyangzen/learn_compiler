# Research: sources/linux/drivers/media/platform/arm/mali-c55/mali-c55-resizer.c

## Purpose
`mali-c55-resizer.c` implements Mali-C55 full-resolution and downscale resizer subdevices. It manages media-bus format negotiation, routing between processed and bypass paths, crop/compose selection, scaler coefficient programming, and stream-time crop/scale register programming.

## Important APIs/Data Structures
- `mali_c55_rsz_filter_coeffs_h` and `mali_c55_rsz_filter_coeffs_v` hold horizontal and vertical scaler coefficient banks.
- `mali_c55_rsz_coef_banks_range_start[]` maps scaling ratio ranges to coefficient banks.
- `rsz_non_bypass_src_fmts[]` allows processed resizer output as RGB121212 or YUV10.
- Key functions include `mali_c55_rsz_program_crop()`, `mali_c55_rsz_program_resizer()`, `mali_c55_rsz_program()`, `__mali_c55_rsz_set_routing()`, and registration helpers.
- `struct mali_c55_resizer` stores id, subdev, pads, route count, capture-device link, and parent device.

## Control Flow
Registration creates an FR resizer with processed and bypass sink pads plus one source pad, and optionally a DS resizer with only processed sink/source pads. State initialization installs routes, requiring exactly one active route. For processed routing, sink defaults to RGB121212 with full-frame crop and compose; for bypass routing, sink defaults to raw Bayer and source code is shifted to 16-bit.

Format enumeration and set-format depend on active route. Crop changes can be applied during streaming if they do not invalidate the fixed compose/output size. Compose changes are disallowed while streaming and limited to downscale no smaller than one-eighth of the crop size. Enable-streams either selects raw bypass for FR or disables bypass and programs crop/scaler registers.

## Dependencies
The file depends on V4L2 subdev routing/streams/selection helpers, media entity APIs, math/minmax helpers, and the shared Mali-C55 format lookup and register access APIs.

## Integration Points
- Core links ISP processed/bypass outputs into resizers and resizer source pads into capture video nodes.
- Capture stream-on enables the associated resizer source pad.
- Resizer programming writes capture-device-relative registers through `mali_c55_cap_dev_write()` and config-space bypass bits through `mali_c55_ctx_update_bits()`.
- The FR bypass route uses ISP format lookup helpers and `MALI_C55_REG_ISP_RAW_BYPASS`.

## Risks
- The vertical coefficient table shown in this snapshot appears shorter than the declared `[8][64]` shape in the visible portion; compile will validate initializer completeness but semantic coefficient correctness needs hardware testing.
- `mali_c55_rsz_shift_mbus_code()` returns `-EINVAL` as `u32`; callers check for zero in at least one path, so invalid formats can become a large nonzero code if validation misses.
- `mali_c55_rsz_calculate_bank()` divides by `rsz_in`; selection code should prevent zero dimensions.
- FR scaling is rejected if `MALI_C55_GPS_FRSCALER_FITTED` is absent, but crop remains available.
- During streaming, only crop can change; userspace must reallocate capture buffers for compose/output-size changes.

## Test/Build Signals
No build was run for this report. Runtime coverage should include route switching while idle, rejection while streaming, processed RGB/YUV format enumeration, bypass raw downshift formats, crop and compose bounds, coefficient bank selection, FR scaler capability gating, and stream-on programming observed through register traces.
