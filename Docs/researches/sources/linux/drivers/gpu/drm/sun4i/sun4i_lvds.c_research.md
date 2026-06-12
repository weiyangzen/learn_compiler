# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_lvds.c

## Purpose
This file implements the LVDS encoder/connector wrapper for TCON channel 0 when a LVDS panel or bridge is connected.

## Important APIs/Data Structures
- `struct sun4i_lvds` stores a DRM connector, encoder, and optional panel.
- `sun4i_lvds_init()` creates the encoder, optional panel-backed connector, and optional bridge attachment.
- Encoder helper callbacks prepare/enable and disable/unprepare the panel.
- Connector helpers fetch display modes from the panel.

## Control Flow
Initialization searches TCON output port 1 endpoint 0 for a panel or bridge. If none exists, it logs that LVDS is disabled and returns success. Otherwise it creates a LVDS encoder constrained to the owning TCON CRTC. For panel outputs it also creates a LVDS connector and attaches it to the encoder. For bridge outputs it attaches the bridge to the encoder.

## Dependencies
The file depends on DRM panel/bridge/of helpers, simple encoder helpers, atomic connector helpers, and `sun4i_tcon` state for CRTC mask and device-tree node access.

## Integration Points
`sun4i_tcon_bind()` calls this when channel 0 is connected to a `panel-lvds` node and LVDS reset/clock prerequisites are present. TCON mode/status programming handles the actual LVDS timing and PHY registers.

## Risks
Missing LVDS reset or alternate clock properties are handled in TCON bind before this file is called; without those, LVDS is intentionally disabled. Error paths clean only initialized DRM objects. Panel and bridge paths are mutually supported but not both actively driven as separate connectors.

## Test/Build Signals
Build signal is successful linkage of `sun4i_lvds_init()`. Runtime signals are LVDS connector modes from the panel, panel prepare/enable ordering, bridge attach success, and visible output from TCON channel 0.
