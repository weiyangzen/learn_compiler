# Research: sources/linux/drivers/media/platform/intel/Kconfig

## Purpose
This Kconfig file exposes the Intel media platform driver menu entry for the PXA27x Quick Capture Interface camera host.

## Important APIs/Data Structures
- Defines `config VIDEO_PXA27x` as a tristate option named `PXA27x Quick Capture Interface driver`.
- Requires `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, and `PXA27x || COMPILE_TEST`.
- Selects `VIDEOBUF2_DMA_SG`, `SG_SPLIT`, and `V4L2_FWNODE`.

## Control Flow
There is no runtime control flow. The file controls whether `pxa_camera.o` can be built and which helper subsystems are selected for that build.

## Dependencies
- Depends on V4L2 platform and video-device support.
- Ties the driver to PXA27x hardware, while allowing compile-test coverage on other architectures.
- Selects scatter-gather vb2 memory support and firmware-node parsing used by the driver.

## Integration Points
- The symbol is consumed by `sources/linux/drivers/media/platform/intel/Makefile`.
- The selected dependencies line up with `pxa_camera.c` usage of vb2 DMA-SG queues, `sg_split()`, and fwnode/OF endpoint parsing.

## Risks
- Missing DMAengine or platform-data dependencies are not explicit here; those may be pulled through broader architecture or driver framework options.
- Compile-test coverage can expose architecture assumptions in the PXA-specific code.

## Test/Build Signals
- Useful build signal is `CONFIG_VIDEO_PXA27x=m` or `y` with `COMPILE_TEST`.
- Configuration should verify that `VIDEOBUF2_DMA_SG`, `SG_SPLIT`, and `V4L2_FWNODE` are selected when the driver is enabled.
