# Research: sources/linux/drivers/media/platform/amlogic/c3/mipi-adapter/Kconfig

## Purpose

This Kconfig file declares the build-time option for the Amlogic C3 MIPI adapter V4L2 driver. The adapter organizes MIPI data and forwards raw data into the C3 ISP pipeline.

## Important APIs/Data Structures

- `config VIDEO_C3_MIPI_ADAPTER` is a tristate option labeled "Amlogic C3 MIPI adapter".
- The option depends on `ARCH_MESON || COMPILE_TEST`, `VIDEO_DEV`, and `OF`.
- It selects `MEDIA_CONTROLLER`, `V4L2_FWNODE`, and `VIDEO_V4L2_SUBDEV_API`.
- The help text identifies the driver as a V4L2 driver for the C3 MIPI adapter and notes module builds via `m`.

## Control Flow

- Kconfig evaluation exposes the option only when the architecture or compile-test path, V4L2 video support, and OF support are enabled.
- Selecting the option as built-in or module enables the Makefile rule that builds `c3-mipi-adap.o`.
- Selected dependencies ensure the media-controller graph, fwnode parsing, and subdev APIs needed by the C file are present.

## Dependencies

- Depends on Meson architecture support or compile-test coverage.
- Depends on V4L2 video device core and OF firmware-description support.
- Selects media-controller and V4L2 fwnode/subdev infrastructure used by the adapter implementation.

## Integration Points

- Integrates with `sources/linux/drivers/media/platform/amlogic/c3/mipi-adapter/Makefile` through `CONFIG_VIDEO_C3_MIPI_ADAPTER`.
- Supports the platform driver with compatible string `amlogic,c3-mipi-adapter` in `c3-mipi-adap.c`.
- Fits into a media graph between the C3 CSI-2 receiver or sensor-facing frontend and the C3 ISP core.

## Risks

- The option does not select clock or runtime-PM helpers because those are core kernel facilities; missing platform resources still fail at probe.
- Enabling the adapter without the matching CSI-2/ISP graph can build successfully but fail runtime async registration with missing endpoints.
- Compile-test coverage can catch API drift but cannot validate Amlogic-specific register behavior.

## Test/Build Signals

- Build signal: `CONFIG_VIDEO_C3_MIPI_ADAPTER=m` or `y` should compile `c3-mipi-adap.o`.
- Kconfig signal: dependency resolution should automatically enable the selected media and V4L2 subdev symbols.
- Runtime signal: a DT node using `amlogic,c3-mipi-adapter` should bind only when the required MMIO resources, clocks, and graph endpoint exist.
