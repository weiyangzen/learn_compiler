# Research: sources/linux/drivers/gpu/drm/udl/udl_edid.c

## Purpose
Reads and probes EDID data from a DisplayLink USB device using vendor control transfers.

## Important APIs and Data Structures
Implements `udl_probe_edid()` and local block reader `udl_read_edid_block()`. The file also defines `udl_edid_read()` even though it is not declared in the local header snippet. It uses `struct udl_device`, USB control messages, and DRM EDID helpers.

## Control Flow
The block reader issues USB control reads for EDID blocks and validates transfer length. Probe reads the EDID header and checks for a valid EDID header pattern. Full EDID read delegates block reads to `drm_edid_read_custom()` through connector state.

## Dependencies
Depends on Linux string helpers, DRM driver/EDID/print APIs, USB helpers via `udl_drv.h`, and local `udl_edid.h`.

## Integration Points
`udl_modeset.c` calls EDID probe for connector detection and EDID read for mode enumeration.

## Risks
USB control transfer failures or short reads make connectors appear disconnected. EDID read behavior depends on the vendor request format remaining correct.

## Test and Build Signals
Signals include valid EDID header detection, successful mode enumeration through DRM EDID helpers, and graceful failure on unplug or unsupported adapters.
