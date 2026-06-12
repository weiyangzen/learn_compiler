# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dpia.c

## Purpose
Implements the DIO-backed HWSS variant for DPIA/USB4 DP tunneling links. It reuses base DIO stream and audio behavior while adding DPIA-specific output enable/disable and MST slot allocation handling.

## Important APIs/Data Structures
- Defines static `dpia_link_hwss` with base DIO hooks and DPIA-specific DP output, lane settings, test pattern, and MST allocation update hooks.
- Uses `DIG_SST_MODE` and `DIG_MST_MODE` from the header for DPIA encoder programming.
- Uses `dc_process_dmub_set_mst_slots` to notify DMUB of tunnel MST slot usage.

## Control Flow
- Allocation update sums all stream slot counts, sends the total to DMUB, logs status, and then updates the DIO encoder allocation table when a link encoder is present.
- Link test pattern programming only forwards `DP_TEST_PATTERN_VIDEO_MODE`; non-video PHY patterns are ignored in this path.
- DPIA link output uses encoder `enable_dpia_output`/`disable_dpia_output` when DPIA pre-training or unified assignment is enabled; otherwise it falls back to DIO DP output behavior.
- Lane settings are a no-op because DPIA does not program physical source lanes through this interface.

## Dependencies
- Includes `link_hwss_dpia.h`, `core_types.h`, base DIO HWSS, and `link_enc_cfg.h`.
- Depends on DMUB MST slot service, DIO link encoder callbacks, link assignment configuration, and FEC decision logic through `link_srv->dp_should_enable_fec`.

## Integration Points
- `can_use_dpia_link_hwss()` selects this path for flexible DIG mapping links with assignable encoders or an explicit `dio_link_enc`.
- DPMS MST payload code calls `update_stream_allocation_table` through this vtable for tunneled MST.
- DPIA detection/factory code marks USB4 links as flexible, which enables this HWSS.

## Risks
- Static `enum dc_status status` in allocation update is shared across calls, which is unnecessary and may confuse concurrency analysis.
- Test pattern support is intentionally narrow; compliance paths expecting more source patterns must not use this HWSS directly.
- Missing `enable_dpia_output` or `disable_dpia_output` callbacks only logs an error, leaving the caller to continue sequencing.

## Test/Build Signals
- Build should verify DMUB and encoder callback symbols are available.
- Runtime validation should include USB4 DPIA SST/MST modes, DP tunnel MST slot accounting, and pre-training on/off configurations.
