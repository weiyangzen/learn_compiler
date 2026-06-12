# Research: sources/linux/drivers/gpu/drm/bridge/cadence/Makefile

## Purpose
This Makefile maps Cadence bridge Kconfig symbols to composite kernel objects for the DSI and MHDP8546 DisplayPort bridge drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_DRM_CDNS_DSI) += cdns-dsi.o` builds the DSI composite object.
- `cdns-dsi-y := cdns-dsi-core.o` makes the core DSI object mandatory when DSI is enabled.
- `cdns-dsi-$(CONFIG_DRM_CDNS_DSI_J721E) += cdns-dsi-j721e.o` conditionally adds J721E DSI wrapper support.
- `obj-$(CONFIG_DRM_CDNS_MHDP8546) += cdns-mhdp8546.o` builds the MHDP8546 composite object.
- `cdns-mhdp8546-y := cdns-mhdp8546-core.o cdns-mhdp8546-hdcp.o` makes core and HDCP support mandatory for MHDP8546.
- `cdns-mhdp8546-$(CONFIG_DRM_CDNS_MHDP8546_J721E) += cdns-mhdp8546-j721e.o` conditionally adds the J721E DP wrapper.

## Control Flow
There is no runtime control flow. Kbuild evaluates the `obj-*` and composite-object variables based on resolved Kconfig symbols, then links the selected object lists into modules or built-in objects.

## Dependencies
- Depends on the sibling Kconfig symbols to decide inclusion.
- Assumes the referenced source files exist in the same `cadence` directory.

## Integration Points
- Connects Kconfig enablement to compiled driver artifacts.
- Produces composite modules/objects that contain common core files and optional SoC wrapper files.
- The parent DRM bridge Makefile includes this directory when configured by the wider kernel build.

## Risks
- If Kconfig symbols change without updating this file, wrapper or core objects can be omitted.
- HDCP support is always linked into MHDP8546 when the driver is enabled, matching Kconfig helper selections.
- Wrapper object names must stay synchronized with source filenames.

## Test/Build Signals
- `make` with `CONFIG_DRM_CDNS_DSI` should compile `cdns-dsi-core.o` and link `cdns-dsi.o`.
- `CONFIG_DRM_CDNS_DSI_J721E=y` adds `cdns-dsi-j721e.o`.
- `CONFIG_DRM_CDNS_MHDP8546` should compile core and HDCP objects and link `cdns-mhdp8546.o`.
- `CONFIG_DRM_CDNS_MHDP8546_J721E=y` adds `cdns-mhdp8546-j721e.o`.
