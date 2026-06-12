# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio.h

## Purpose
Declares the public DIO HWSS interface used by link HWSS selection and DPMS programming. It exposes the DIO vtable getter, capability predicate, and concrete helpers for stream, link, MST, and audio control.

## Important APIs/Data Structures
- Declares `get_dio_link_hwss()` and `can_use_dio_link_hwss()`.
- Declares stream encoder setup/reset/attribute functions and DP link output/test/lane functions.
- Declares audio setup/enable/disable and MST allocation update helpers.
- Pulls in `link_hwss.h` and `link_service.h` for `struct link_hwss`, `struct dc_link`, `struct link_resource`, `struct pipe_ctx`, and related display types.

## Control Flow
- This header has no runtime control flow. It establishes the callable contract implemented by `link_hwss_dio.c` and reused by DIO-derived variants such as DPIA and fixed-VS/PE retimer paths.

## Dependencies
- Depends on the link service and HWSS type definitions.
- Consumers must provide initialized `pipe_ctx`, `dc_link`, `link_resource`, encoder resources, link settings, and lane settings matching the selected link path.

## Integration Points
- Included by DIO retimer and DPIA HWSS implementations to reuse base DIO helpers.
- Used by DPMS/link HWSS selection paths to invoke DIO behavior through `struct link_hwss`.

## Risks
- The header exposes low-level programming helpers directly, so callers can bypass vtable selection if misused.
- Function prototypes rely on externally defined display structures; mismatched include ordering or stale declarations would fail the AMD display build.

## Test/Build Signals
- A successful build verifies prototype consistency with `link_hwss_dio.c` and all DIO consumers.
- Functional validation comes from DIO display modes using DP, HDMI, DVI/LVDS, audio, and MST payload updates.
