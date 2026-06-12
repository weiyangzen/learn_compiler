# Research: sources/linux/drivers/media/spi/Kconfig

## Purpose
This Kconfig fragment defines the Media SPI Adapters menu and the build-time configuration options for SPI-connected media devices in this directory.

## Important APIs/data structures
The file defines `config CXD2880_SPI_DRV` for Sony CXD2880 SPI support and `config VIDEO_GS1662` for the Gennum serializer driver. The surrounding menu is active only under `if VIDEO_DEV && SPI`. The ancillary-driver comment is displayed when `MEDIA_HIDE_ANCILLARY_SUBDRV && SPI`.

## Control flow
Kconfig control flow is declarative. If both `VIDEO_DEV` and `SPI` are enabled, the menu appears. `CXD2880_SPI_DRV` is a tristate depending on `DVB_CORE && SPI` and defaults to module when media subdriver autoselection is disabled. `VIDEO_GS1662` is a tristate depending on `SPI && VIDEO_DEV` and selects media controller and V4L2 subdev API support.

## Dependencies
The CXD2880 option depends on DVB core and SPI. The GS1662 option depends on SPI and video device support and selects additional media framework features. The whole file depends structurally on upper-level media Kconfig inclusion.

## Integration points
`CXD2880_SPI_DRV` controls compilation of `cxd2880-spi.o` in the directory Makefile. `VIDEO_GS1662` controls `gs1662.o`. These symbols are the user-visible bridge between kernel configuration and source files in `drivers/media/spi`.

## Risks
Because the menu is nested under `VIDEO_DEV && SPI`, the CXD2880 SPI option also implicitly requires `VIDEO_DEV` even though the config line itself only says `DVB_CORE && SPI`. Defaulting CXD2880 to module only when subdriver autoselection is disabled can surprise users expecting automatic enablement.

## Test/build signals
Signals are visible in generated `.config` values and Makefile object selection. Test by configuring `CXD2880_SPI_DRV=m/y`, verifying `cxd2880-spi.o` is built, checking dependency prompts under `menuconfig`, and confirming disabled `VIDEO_DEV` or `SPI` hides the menu.
