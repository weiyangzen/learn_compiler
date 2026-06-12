# Research: sources/linux/drivers/media/platform/amlogic/c3/mipi-csi2/Kconfig

## Purpose

This Kconfig file declares the build option for the Amlogic C3 MIPI CSI-2 receiver driver. The receiver ingests MIPI data from an image sensor and exposes it as a V4L2 subdevice in the media pipeline.

## Important APIs/Data Structures

- `config VIDEO_C3_MIPI_CSI2` is a tristate option labeled "Amlogic C3 MIPI CSI-2 receiver".
- The option depends on `ARCH_MESON || COMPILE_TEST`, `VIDEO_DEV`, and `OF`.
- It selects `MEDIA_CONTROLLER`, `V4L2_FWNODE`, and `VIDEO_V4L2_SUBDEV_API`.
- Help text describes the driver as receiving MIPI data from an image sensor and allows module builds with `m`.

## Control Flow

- Kconfig only exposes this option when the architecture/compile-test, V4L2, and OF prerequisites are satisfied.
- Enabling the symbol feeds `CONFIG_VIDEO_C3_MIPI_CSI2` into the local Makefile.
- Selected V4L2 infrastructure matches the implementation's use of fwnode endpoint parsing and async subdevice registration.

## Dependencies

- Depends on OF graph descriptions for runtime binding.
- Depends on V4L2 video device support and the media-controller framework.
- Selects V4L2 subdev and fwnode APIs used by the C source.

## Integration Points

- Integrates with the local Makefile through `CONFIG_VIDEO_C3_MIPI_CSI2`.
- Supports the platform driver compatible string `amlogic,c3-mipi-csi2` in `c3-mipi-csi2.c`.
- Intended pipeline position is between an image sensor and the C3 MIPI adapter.

## Risks

- Build enablement alone does not guarantee a working pipeline; firmware graph endpoints, lane configuration, clocks, and MMIO resources must also be valid.
- The Kconfig option does not select sensor drivers, so upstream camera support is separate.
- Compile-test can catch API changes but not physical-lane timing or SoC register assumptions.

## Test/Build Signals

- Build signal: `CONFIG_VIDEO_C3_MIPI_CSI2=m` or `y` should build `c3-mipi-csi2.o`.
- Dependency signal: selected media and V4L2 subdev/fwnode options should be enabled automatically.
- Runtime signal: a DT node with compatible `amlogic,c3-mipi-csi2` and a valid sensor endpoint should bind and register a subdevice.
