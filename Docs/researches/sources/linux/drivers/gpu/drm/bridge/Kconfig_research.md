# Research: sources/linux/drivers/gpu/drm/bridge/Kconfig

## Purpose
This Kconfig file defines the DRM bridge framework options and the menu of display bridge drivers built under `drivers/gpu/drm/bridge`.

## Important APIs/Data Structures
Top-level symbols include always-enabled `DRM_BRIDGE` and `DRM_PANEL_BRIDGE`, plus tristate helper bridges such as `DRM_AUX_BRIDGE` and `DRM_AUX_HPD_BRIDGE`. The menu defines many hardware driver symbols, including Chipone, Chrontel, Lontium, ITE, Toshiba, TI, Samsung, NWL, and others, then sources Analogix, ADV7511, Cadence, i.MX, and Synopsys submenus.

## Control Flow
Kconfig dependency resolution selects helper libraries such as `DRM_KMS_HELPER`, `DRM_PANEL_BRIDGE`, `DRM_MIPI_DSI`, `REGMAP_I2C`, DP/HDMI helpers, PHY helpers, and audio/CEC support where needed. The Makefile consumes these symbols to include objects or subdirectories.

## Dependencies
All bridge options sit under DRM and `DRM_BRIDGE`. Individual entries constrain OF, I2C/SPI, clocks, PHY, Type-C, audio, or SoC architecture support.

## Integration Points
Display-controller drivers depend on these bridge symbols when connecting panels, HDMI/DP transmitters, DSI converters, or simple connectors through the DRM bridge chain.

## Risks
Incorrect `select` statements can produce link failures or hidden runtime dependencies. Broad `COMPILE_TEST` support may cover syntax while missing hardware-specific behavior.

## Test/Build Signals
Build signals are `allyesconfig`, `allmodconfig`, and targeted bridge symbol builds. Runtime signals are successful bridge registration, attach ordering, and helper availability for panel, DSI, DP, HDMI, audio, and CEC features.
