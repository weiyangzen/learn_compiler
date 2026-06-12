# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_panel.h

## Purpose

`dp_panel.h` defines the public sink/panel state shared by MSM DP display, link, and controller code. It describes the active display mode, cached DPCD/EDID state, negotiated link information, PSR capability, VSC SDP support, video-test state, and panel helper APIs.

## Important APIs/Data Structures

- `struct msm_dp_display_mode` wraps a DRM mode with bpp, sync polarity flags, and output-format state for YUV420.
- `struct msm_dp_panel_psr` stores eDP PSR version and capability bytes.
- `struct msm_dp_panel` stores raw DPCD, downstream-port info, negotiated `struct msm_dp_link_info`, cached `drm_edid`, connector pointer, current mode, PSR data, video-test flag, VSC SDP support, hardware revision, and maximum bandwidth code.
- Public functions cover sink capability reads, mode enumeration, bpp selection, sink request handling, timing programming, TPG control, DSC DTO clearing, VSC SDP control, and allocation/free.
- Inline validators `is_link_rate_valid()` and `is_lane_count_valid()` constrain rates and lane counts to supported DP values.

## Control Flow

The header defines data passed through the DP hotplug and modeset flow. HPD high reads sink caps into `struct msm_dp_panel`; bridge get-modes exposes cached EDID modes; bridge mode-set copies a selected mode into `msm_dp_display_mode`; stream enable initializes panel info and programs timing; compliance requests can set `video_test` and later use test bpp; and disconnect frees or resets relevant state through implementation helpers.

## Dependencies

The header includes DRM modes and MSM DRM display types, plus local AUX and link headers. It relies on DRM EDID and connector types referenced through forward declarations or included headers.

## Integration Points

- `dp_display.c` owns the public panel pointer and calls most public functions.
- `dp_link.c` and `dp_panel.c` share link validation helpers and link-info structures.
- `dp_ctrl.c` consumes panel mode and link info during stream and training setup.
- DRM connector EDID state is updated through this panel abstraction.
- VSC SDP support is used by YUV420 mode validation and wide-bus decisions.

## Risks

- `drm_edid` ownership is internal to panel allocation/free; external users should not free it.
- `msm_dp_mode` combines DRM mode data with transport bpp and format flags, so partial updates can desynchronize timing and bandwidth calculations.
- `max_bw_code` defaults to HBR3 in implementation; board limits also come through link parsing, so both layers must stay consistent.
- Inline validators accept only 1, 2, or 4 lanes and standard RBR/HBR/HBR2/HBR3 bandwidth codes.

## Test/Build Signals

- Compilation verifies struct layout across display, panel, link, and controller code.
- Runtime signals include correct cached DPCD/EDID updates after HPD, valid bpp calculation, and mode programming that reflects selected sync polarities and YUV420 state.
- Compliance tests should toggle `video_test` and use the public bpp helpers without corrupting normal mode selection.
