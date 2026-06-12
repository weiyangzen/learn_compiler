# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/omapdss.h

## Purpose
This header defines the core OMAP DSS-facing types and APIs used by the omapdrm driver and DSS output drivers. It names display types, DISPC channels, output IDs, overlay/manager/writeback structures, DSI hooks, DSS device registration/connection functions, manager operations, interrupt registration, and DSS init/exit entry points.

## Important APIs/Data Structures
Key data structures include `struct omap_dss_device`, which represents an internal output or external display pipeline element; `struct omap_overlay_info`, `struct omap_overlay_manager_info`, and `struct omap_dss_writeback_info`, which carry scanout, manager, and writeback configuration; and `struct omapdss_dsi_ops`, which abstracts DSI manual update/video-mode behavior. Important enums include display types, overlay IDs, DSS channels, output IDs, load modes, signal levels/edges, VENC types, rotation types, and overlay capability bits. Public APIs cover output registration, output lookup/connection, DISPC ISR registration, manager timing/config/enable/update/framedone operations, and DSS stack init.

## Control Flow
This file has no executable flow, but it defines the call graph shape: output drivers register `omap_dss_device` instances, the DRM driver discovers and connects them, encoders/bridges call manager functions to set timings and enable channels, and CRTC/DISPC code handles IRQs and framedone callbacks.

## Dependencies
It depends on DRM color management, CRTC/mode types, Linux device/list/interrupt primitives, platform data, and `struct videomode`. It forward-declares DSS, DISPC, connector, private DRM, HDMI, and ALSA-related structures to keep the header broadly usable.

## Integration Points
Nearly every listed DSS and omapdrm file uses this header. HDMI/SDI/VENC output drivers fill `omap_dss_device`, `output.c` implements output/manager helpers, `omap_drv.c` discovers outputs and creates pipelines, and `omap_crtc.c` implements the manager callbacks exposed here.

## Risks
This is a central cross-module ABI; changing enum values, structure fields, or callback semantics can break output registration, scanout setup, or atomic modeset behavior. `channels[]`, output IDs, and display types are assumed by multiple call sites. Some APIs take `enum omap_channel`, so invalid channel values can index private arrays.

## Test/Build Signals
Build coverage is broad because many driver files include this header. Runtime signals include successful DSS stack readiness, output registration/discovery, pipeline creation, manager enable/disable, vblank/framedone interrupts, and working display scanout across HDMI, SDI, VENC, DSI, and DPI outputs.
