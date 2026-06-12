# Research: sources/linux/drivers/gpu/drm/tidss/tidss_kms.c

## Purpose
Initializes DRM mode configuration for TIDSS and defines the atomic commit/check behavior needed by the hardware and bridge ordering.

## Important APIs/Data Structures
Public entry point is `tidss_modeset_init`. Static pieces include `tidss_atomic_commit_tail`, `tidss_atomic_check`, mode config functions, mode config helper functions, and `tidss_dispc_modeset_init`.

## Control Flow
Modeset init creates DRM mode config, discovers panels/bridges for each VP from device tree, builds primary planes and CRTCs for connected pipes, creates encoders, then creates overlay planes for remaining hardware planes. Atomic commit opens runtime PM, manually orders bridge disable/CRTC disable/post-disable and pre-enable/CRTC enable/bridge enable, commits planes, waits for flips, cleans up, and releases runtime PM.

## Dependencies
Uses DRM atomic, bridge, framebuffer, OF, panel, and vblank helpers plus local CRTC, DISPC, encoder, plane, and driver APIs.

## Integration Points
Called from `tidss_drv.c` probe after DISPC and OLDI init. It supplies the DRM objects consumed later by IRQ and atomic commit code.

## Risks
The manual bridge/CRTC ordering is intentional for TI OLDI/DSI needs; changing it can break encoder setup. Pipe count controls CRTC masks, so missing bridge/panel discovery affects all planes.

## Test/Build Signals
Successful modeset init, vblank init, connector enumeration, and atomic modesets are expected. Failures often identify absent panel/bridge nodes or incompatible panel connector types.
