# Research: sources/linux/include/drm/bridge/dw_dp.h

## Purpose
This header declares the Synopsys DesignWare DisplayPort bridge binding interface for DRM drivers.

## Important APIs and Data Structures
An anonymous enum defines DesignWare DP instance flags or identifiers. `struct dw_dp_plat_data` carries platform data needed by the bridge. `dw_dp_bind()` binds a device and DRM encoder to platform data and returns an opaque `struct dw_dp`.

## Control Flow
SoC display drivers prepare platform data and call `dw_dp_bind()` during DRM/component initialization to create and attach the DP bridge to an encoder.

## Dependencies
The header depends on Linux device declarations and DRM encoder forward declarations.

## Integration Points
DesignWare DP host drivers and SoC glue code use this interface to share a common bridge implementation while keeping platform setup outside the core bridge.

## Risks
Platform data must accurately describe lanes, PHY, HPD, and integration quirks expected by the implementation. Binding failures must be unwound by the caller’s component/probe path.

## Test and Build Signals
Signals include DesignWare DP bridge builds, successful bind during DRM probe, encoder attachment, DP link training, and clean error handling when platform data is incomplete.
