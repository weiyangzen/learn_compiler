# Research: sources/linux/drivers/gpu/drm/bridge/cadence/Kconfig

## Purpose
This Kconfig file declares build-time configuration symbols for Cadence DRM bridge drivers: DPI-to-DSI and DPI-to-DisplayPort MHDP8546, plus optional TI J721E wrapper support for each.

## Important APIs/Data Structures
- `DRM_CDNS_DSI` is a tristate for the Cadence DPI/DSI bridge.
- `DRM_CDNS_DSI_J721E` is a bool wrapper option enabled inside the DSI block.
- `DRM_CDNS_MHDP8546` is a tristate for the Cadence DPI/DP bridge.
- `DRM_CDNS_MHDP8546_J721E` is a bool wrapper option depending on `ARCH_K3 || COMPILE_TEST`.
- Selects pull in DRM helper, MIPI DSI, panel bridge, generic PHY/DPHY, videomode, DP helper, HDCP helper, and display helper support as appropriate.

## Control Flow
There is no runtime control flow. Kconfig dependency flow makes the wrapper options visible only when their parent bridge option is enabled, and it constrains the MHDP8546 J721E wrapper to K3 platforms or compile testing.

## Dependencies
- Both main bridge options depend on OF.
- DSI selects MIPI DSI, panel bridge, KMS helper, generic PHY, MIPI DPHY, and videomode helpers.
- MHDP8546 selects DP, HDCP, display, KMS, and panel bridge helpers.

## Integration Points
- These symbols drive object inclusion in the sibling Makefile.
- The wrapper options add J721E-specific object files to the parent driver modules.
- Menu help describes the drivers as internal SoC-embedded bridges taking DPI input.

## Risks
- Broad `select` usage can force helper dependencies on when the bridge is enabled.
- Wrapper defaults are `y` within parent blocks, so enabling the parent can include wrapper code unless dependencies prevent it.
- OF dependency means non-DT platform builds cannot select these drivers normally.

## Test/Build Signals
- `CONFIG_DRM_CDNS_DSI=m/y` should build `cdns-dsi`.
- `CONFIG_DRM_CDNS_MHDP8546=m/y` should build `cdns-mhdp8546`.
- Enabling J721E wrapper symbols should add the respective wrapper object files listed in the Makefile.
