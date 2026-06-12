# Research: sources/linux/drivers/gpu/drm/udl/udl_edid.h

## Purpose
Declares the UDL EDID probing interface shared with modesetting code.

## Important APIs and Data Structures
Forward declares DRM connector/EDID and `struct udl_device`; declares `bool udl_probe_edid(struct udl_device *udl)`.

## Control Flow
No runtime flow is present; it exposes the EDID probe hook for connector detection.

## Dependencies
Depends only on Linux types and forward declarations.

## Integration Points
Included by `udl_edid.c` and `udl_modeset.c`.

## Risks
The header declares probe but not every EDID helper implemented in `udl_edid.c`, so callers using undeclared helpers depend on external declarations or compiler settings.

## Test and Build Signals
Build success of UDL modeset and EDID objects validates visible declarations for current compiler settings.
