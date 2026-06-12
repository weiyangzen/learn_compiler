# Research: sources/linux/drivers/gpu/drm/tegra/plane.h

## Purpose
`plane.h` declares Tegra plane objects, extended plane state, and common helper functions shared by legacy DC planes and display-hub shared planes.

## Important APIs/data structures
`struct tegra_plane` wraps `struct drm_plane` with a display controller pointer, register offset, hardware index, and interconnect paths. `struct tegra_cursor` extends it with cursor BO and dimensions. `struct tegra_plane_state` extends DRM plane state with up to three host1x mappings/IOVAs, tiling, hardware format/swap, reflection flags, legacy blending state, opacity, and bandwidth values. Inline helpers convert DRM plane/state pointers to Tegra types.

## Control flow
The header does not execute logic. It defines the state carried through DRM atomic duplicate/check/update/cleanup paths and declares helpers implemented by `plane.c`.

## Dependencies
It depends on DRM plane declarations and forward declarations for interconnect paths, Tegra BOs, and Tegra display controllers. The tiling field uses `struct tegra_bo_tiling` from the local GEM API.

## Integration points
`hub.c` embeds `struct tegra_plane` inside `struct tegra_shared_plane`. DC-specific code uses the same funcs and state layout for legacy windows and cursors. Framebuffer pinning, format conversion, bandwidth voting, and legacy blending all operate through this common header contract.

## Risks
The arrays for mappings and IOVAs have a fixed size of three planes, matching supported framebuffer plane counts in this driver. Any future format with more planes would need structure and helper updates. State fields mix atomic desired state with live pinning resources, so duplication/reset rules are critical.

## Test/build signals
Compilation across `plane.c`, `hub.c`, and DC code validates the declarations. Runtime signals include correct mapping lifetime, atomic state duplication without stale mappings, and bandwidth/interconnect setup using the declared state fields.
