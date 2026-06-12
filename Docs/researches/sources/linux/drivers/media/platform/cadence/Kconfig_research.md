# Research: sources/linux/drivers/media/platform/cadence/Kconfig

## Purpose
This Kconfig fragment declares Cadence media platform driver options for MIPI CSI-2 receiver and transmitter controllers.

## Important APIs/data structures
The symbols are `VIDEO_CADENCE_CSI2RX` and `VIDEO_CADENCE_CSI2TX`, both tristate. RX selects media controller, V4L2 subdevice API, V4L2 fwnode, generic PHY, and generic MIPI D-PHY helpers. TX selects media controller, V4L2 subdevice API, and V4L2 fwnode.

## Control flow
When either option is enabled, the Cadence Makefile builds the corresponding object. Kconfig dependency resolution hides both options unless `VIDEO_DEV` is enabled.

## Dependencies
Both drivers depend on `VIDEO_DEV`. RX additionally selects PHY infrastructure because it can configure an external MIPI D-PHY. TX does not select generic PHY here because the listed implementation uses internal D-PHY register setup rather than the generic PHY API.

## Integration points
The symbols are consumed by `sources/linux/drivers/media/platform/cadence/Makefile` to build `cdns-csi2rx.o` and `cdns-csi2tx.o`. They integrate Cadence bridge subdevices into media-controller pipelines.

## Risks
The Kconfig options enable bridge drivers only; complete runtime operation still requires endpoint graph descriptions, clocks/resets, remote source/sink subdevices, and valid lane configuration.

## Test/build signals
Expected build artifacts are `cdns-csi2rx.o` or `cdns-csi2tx.o` built-in/module objects. Kconfig visibility and successful compile with `COMPILE_TEST` are basic signals before hardware validation.
