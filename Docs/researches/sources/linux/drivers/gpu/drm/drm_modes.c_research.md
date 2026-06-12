# Research: sources/linux/drivers/gpu/drm/drm_modes.c

## Purpose

This file implements DRM display-mode creation, timing generation, validation, comparison, sorting, command-line parsing, Device Tree/videomode conversion, userspace ABI conversion, YCbCr 4:2:0 capability checks, and preferred-mode marking. It is the common modeline utility layer used by DRM connectors, helpers, and userspace-facing ioctl paths.

## Important APIs/Data Structures

- `struct drm_display_mode` is allocated, copied, named, validated, converted, and destroyed by this file.
- Creation APIs include `drm_mode_create()`, `drm_mode_destroy()`, `drm_mode_duplicate()`, `drm_analog_tv_mode()`, `drm_cvt_mode()`, `drm_gtf_mode_complex()`, `drm_gtf_mode()`, and `drm_mode_create_from_cmdline_mode()`.
- List helpers include `drm_mode_probed_add()`, `drm_connector_list_update()`, `drm_mode_prune_invalid()`, `drm_mode_sort()`, and `drm_set_preferred_mode()`.
- Timing helpers include `drm_mode_set_name()`, `drm_mode_vrefresh()`, `drm_mode_get_hv_timing()`, and `drm_mode_set_crtcinfo()`.
- Equality and validation helpers include `drm_mode_match()`, `drm_mode_equal()`, `drm_mode_equal_no_clocks()`, `drm_mode_equal_no_clocks_no_stereo()`, `drm_mode_validate_driver()`, `drm_mode_validate_size()`, and `drm_mode_validate_ycbcr420()`.
- ABI and external-format conversion helpers include videomode/OF helpers under compile guards, `drm_mode_convert_to_umode()`, and `drm_mode_convert_umode()`.
- `struct drm_cmdline_mode`, `struct drm_named_mode`, and the static named-mode table represent parsed command-line modes and analog TV presets.

## Control Flow

- Basic allocation and list insertion are minimal: modes are zeroed with `kzalloc`, added to a connector's `probed_modes` list under `mode_config.mutex`, copied while preserving or initializing list heads, and freed with `kfree`.
- Analog TV mode generation selects NTSC-like or PAL-like timing tables, computes horizontal and vertical porch/sync values from nanosecond constraints, supports a BT.601 exception at 13.5 MHz, and fills a driver mode or fails if timing constraints cannot be met.
- CVT and GTF generators translate requested resolution, refresh, interlace, margins, and reduced blanking into integer modelines, set sync polarity flags, name the mode, and return a heap-allocated mode.
- Videomode conversion maps active area, porch lengths, sync lengths, pixel clock, and display flags between DRM and generic `videomode` structures. OF helpers obtain those timings from Device Tree.
- `drm_mode_set_crtcinfo()` derives CRTC timings from logical mode timings and adjusts for interlace halving, doublescan, vscan, and selected stereo layouts before computing blanking boundaries.
- Equality helpers compare selected subsets of timings, clocks, flags, 3D flags, and aspect ratio. Clock comparison converts to picoseconds when both clocks are nonzero.
- Validation first rejects illegal type/flag bits, zero clocks, and invalid sync/total ordering, then delegates to a driver `mode_valid` hook when present. Invalid modes can be pruned with optional diagnostic output.
- `drm_connector_list_update()` merges freshly probed modes into the connector's active mode list, replacing stale modes, preserving preferred timings, merging type bits, and destroying duplicate probed modes.
- Command-line parsing splits mode name/resolution, bpp, refresh, extras, and comma-separated options; supports named analog TV modes; then creates a CVT, GTF, or analog TV mode and tags it as user-defined.
- Userspace conversion moves picture aspect ratio between userspace flag bits and the kernel `picture_aspect_ratio` field, validates imported modes through the driver path, and computes CRTC info.

## Dependencies

- DRM core types for connectors, devices, display info, EDID/CEA matching, and mode flags/status values.
- Linux list sorting, character classification, overflow helpers, `KHZ2PICOS()`, and integer division helpers.
- Optional `CONFIG_VIDEOMODE_HELPERS` and `CONFIG_OF` support depend on generic videomode and Device Tree timing APIs.
- Driver-specific validation is supplied through `dev->mode_config.funcs->mode_valid`.
- YCbCr 4:2:0 helpers depend on CEA VIC matching and HDMI display-info bitmaps.

## Integration Points

- Connector probing paths add modes to `probed_modes`, validate/prune/sort them, and merge them into the exposed connector mode list through these helpers.
- fbdev-style and kernel command-line modes are parsed into `struct drm_cmdline_mode` and converted into real DRM modes for forced connector configuration.
- DRM_IOCTL paths use `drm_mode_convert_to_umode()` and `drm_mode_convert_umode()` to cross the kernel/userspace ABI boundary.
- OF panel and display-timing parsers feed fixed panel modes through the videomode conversion helpers.
- HDMI/CEA display-info consumers use the 4:2:0 helper functions to filter modes depending on source and sink capabilities.

## Risks

- Timing generation is integer arithmetic heavy. Rounding differences can shift porch or clock values, and invalid arithmetic can reject otherwise intended modes.
- `drm_mode_vrefresh()` explicitly guards overflow; changes to clock, total, or scan calculations must preserve those overflow checks.
- Command-line parsing accepts several compact syntaxes and freestanding options. Small delimiter changes can break existing kernel command-line compatibility.
- Mode equality can intentionally ignore selected fields, so callers must choose match flags that fit their use case.
- `drm_connector_list_update()` assumes `mode_config.mutex` is held and owns destruction of duplicate probed modes; callers must not reuse modes after handing them to this list.
- Userspace conversion rejects invalid aspect-ratio flag combinations and driver-invalid imported modes, which can surface as `-EINVAL` even when raw timings look plausible.

## Test/Build Signals

- Build coverage is broad through exported modeline, parser, validation, conversion, and YCbCr helper symbols.
- Parser tests should cover named modes, numeric modes, CVT/reduced blanking flags, bpp, refresh, interlace, margins, force flags, rotation/reflection, panel orientation, TV margins, and invalid delimiter cases.
- Timing tests should cover NTSC/PAL analog generation, CVT/GTF interlace, reduced blanking, margins, and the 1366x768 fixup path.
- Validation tests should cover bad type/flag bits, zero clocks, illegal horizontal/vertical ordering, driver `mode_valid` failures, size failures, and YCbCr 4:2:0-only filtering.
- List tests should verify stale replacement, preferred-mode merging, duplicate destruction, sorting preference order, and required locking around probed-mode list updates.
