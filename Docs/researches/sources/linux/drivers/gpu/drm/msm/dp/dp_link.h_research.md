# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_link.h

## Purpose

`dp_link.h` defines the public link-layer state and APIs for MSM DP. It carries DP link capabilities, compliance-test video/audio parameters, PHY training state, lane mapping, and board-level maximums from link discovery into the display, panel, and controller layers.

## Important APIs/Data Structures

- `struct msm_dp_link_info` stores DPCD revision, selected link rate, supported eDP link-rate table entries, link-rate-set index, lane count, and enhanced-framing capability flags.
- `struct msm_dp_link_test_video` and `struct msm_dp_link_test_audio` mirror DP automated-test video and audio parameters.
- `struct msm_dp_link_phy_params` carries selected PHY test pattern and requested voltage/pre-emphasis levels.
- `struct msm_dp_link` aggregates LTTPR capabilities, sink request/response bits, sink count, test payloads, link info, lane map, and board maximum lane/rate limits.
- `msm_dp_link_bit_depth_to_bpp()` converts validated DP test bit depths to display bpp.
- Public helpers process requests, send test responses, adjust training levels, manage sink power state, and allocate the link object.

## Control Flow

The header establishes the data flow used by implementation modules. `msm_dp_link_get()` creates and initializes `struct msm_dp_link`; `dp_panel.c` updates `link_params` after reading sink capabilities; `dp_link.c` updates `sink_request`, `test_*`, and `phy_params` after IRQ_HPD parsing; `dp_ctrl.c` consumes link parameters during training; and `dp_display.c` decides user-visible HPD and compliance actions from the request bits.

## Dependencies

The header includes `dp_aux.h` and DRM DP helper definitions for constants such as DPCD sizes, supported-rate counts, and DP test bit-depth values. It also relies on Linux device and DRM AUX types in its function prototypes.

## Integration Points

- `dp_panel.h` embeds `struct msm_dp_link_info` in `struct msm_dp_panel` and uses lane/rate validation helpers.
- `dp_display.c` checks `sink_request` bits such as `DS_PORT_STATUS_CHANGED`, `DP_TEST_LINK_VIDEO_PATTERN`, `DP_TEST_LINK_TRAINING`, and `DP_LINK_STATUS_UPDATED`.
- Controller training reads `link_params`, `lane_map[]`, `phy_params`, `max_dp_lanes`, and `max_dp_link_rate`.
- Compliance paths use `test_response`, `test_video`, and `test_audio` across link, display, panel, and audio/controller code.

## Risks

- The public structs are mutable shared state; users must agree which layer owns each field at each point in HPD or training flow.
- `msm_dp_link_bit_depth_to_bpp()` assumes already validated input and returns zero for unknown values; callers must handle a zero bpp result.
- Request bit definitions combine DRM DP constants with local `DS_PORT_STATUS_CHANGED`, so tests should ensure no accidental bit collision.
- Lane arrays are fixed to four entries even when fewer lanes are used.

## Test/Build Signals

- Compilation verifies all link users share the same public layout and constants.
- Compliance tests should exercise the bit-depth conversion for 6, 8, 10, and unknown bit depths.
- HPD IRQ tests should show `sink_request` bits flowing through display and controller handling without stale fields after reset.
