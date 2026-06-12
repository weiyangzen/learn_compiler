# Research: sources/linux/drivers/media/platform/amlogic/c3/mipi-csi2/Makefile

## Purpose

This Makefile wires the C3 MIPI CSI-2 receiver Kconfig symbol to its implementation object. It builds the receiver source only when `CONFIG_VIDEO_C3_MIPI_CSI2` is enabled.

## Important APIs/Data Structures

- `obj-$(CONFIG_VIDEO_C3_MIPI_CSI2) += c3-mipi-csi2.o` is the only build rule.
- `c3-mipi-csi2.o` corresponds to the platform subdevice implementation in `c3-mipi-csi2.c`.
- The SPDX tag marks the file GPL-2.0-only.

## Control Flow

- Kbuild includes the object in built-in or modular output based on the Kconfig symbol value.
- Disabled configuration omits the CSI-2 receiver object entirely.
- No additional object composition or custom compiler flags are defined.

## Dependencies

- Depends on the `VIDEO_C3_MIPI_CSI2` symbol declared by the local Kconfig file.
- Relies on standard kernel Kbuild `obj-*` mechanics.
- Source-level dependencies are handled by the C file and selected Kconfig dependencies.

## Integration Points

- Integrates the CSI-2 receiver driver into the media platform build.
- The object contains the `c3_mipi_csi_driver` platform-driver registration.
- It pairs with the Kconfig option for module or built-in selection.

## Risks

- Renaming the implementation file without updating this Makefile will break selected builds.
- Additional split source files would require expanding the Makefile to aggregate objects.
- Build inclusion is independent of runtime DT graph correctness.

## Test/Build Signals

- Build signal: enabling `CONFIG_VIDEO_C3_MIPI_CSI2` should compile `c3-mipi-csi2.o`.
- Module signal: modular builds should produce a loadable driver containing the C3 CSI-2 receiver platform driver.
- Negative signal: disabling the config should leave this directory with no compiled object.
