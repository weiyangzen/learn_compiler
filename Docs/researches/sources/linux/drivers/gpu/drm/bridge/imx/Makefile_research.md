# Research: sources/linux/drivers/gpu/drm/bridge/imx/Makefile

## Purpose

This Makefile maps i.MX DRM bridge Kconfig symbols to the object files built in `drivers/gpu/drm/bridge/imx`.

## Important APIs/Data Structures

- Each `obj-$(CONFIG_...) += ...o` line binds a Kconfig symbol to one bridge or helper object.
- Listed objects include LDB helper, legacy bridge, i.MX8MP HDMI TX/PAI/PVI, i.MX8QM/QXP LDB, pixel combiner, pixel link, PXL2DPI, and i.MX93 MIPI DSI.

## Control Flow

- Kbuild includes this Makefile after Kconfig resolves symbol values.
- Built-in symbols add objects to the built-in list; module symbols produce loadable modules where supported.
- Helper object compilation follows `CONFIG_DRM_IMX_LDB_HELPER`, selected by dependent LDB drivers.

## Dependencies

- Depends on the sibling `Kconfig` for symbol definitions and dependency resolution.
- Depends on the existence of the referenced `.c` files in the same directory.
- Uses standard Linux Kbuild `obj-y`/`obj-m` expansion semantics.

## Integration Points

- Provides the build link between i.MX bridge configuration and compiled driver code.
- Must stay synchronized with source file names and Kconfig symbol names.

## Risks

- A missing object line means a visible Kconfig option builds nothing.
- A stale object name breaks builds only when the corresponding symbol is enabled.
- Helper ordering is left to Kbuild and symbol dependencies, so code should not rely on link order side effects.

## Test/Build Signals

- Enabling each `CONFIG_DRM_IMX*` symbol should compile the matching object.
- `make drivers/gpu/drm/bridge/imx/` with relevant configs validates object names.
- Module builds should produce expected `.ko` outputs for tristate-enabled drivers.
