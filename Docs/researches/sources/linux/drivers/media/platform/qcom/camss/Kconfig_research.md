# Research: sources/linux/drivers/media/platform/qcom/camss/Kconfig

## Purpose

This Kconfig file defines the Qualcomm V4L2 Camera Subsystem driver option.

## Important APIs/Data Structures

- `config VIDEO_QCOM_CAMSS` is a tristate symbol with prompt `Qualcomm V4L2 Camera Subsystem driver`.
- Dependencies require `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, and either Qualcomm architecture with `IOMMU_DMA` or `COMPILE_TEST`.
- It selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_SG`, and `V4L2_FWNODE`.

## Control Flow

- During configuration, this symbol becomes available only when the dependency expression is satisfied.
- When enabled, selected media/V4L2 support symbols are forced on to satisfy CAMSS build/runtime requirements.

## Dependencies

- Depends on V4L2 core video-device support and platform-driver infrastructure.
- Requires DMA/IOMMU support on Qualcomm builds or compile-test coverage elsewhere.
- Selected features match CAMSS use of media graphs, subdevices, scatter-gather vb2 memory, and fwnode endpoint parsing.

## Integration Points

- `sources/linux/drivers/media/platform/qcom/camss/Makefile` builds `qcom-camss.o` from this symbol.
- The parent Qualcomm Kconfig sources this file.

## Risks

- Missing dependency selections would produce build failures in CAMSS source files that use media controller, fwnode, subdev, or vb2 APIs.
- Overly broad `COMPILE_TEST` exposure can reveal architecture assumptions in register, clock, or DMA code.

## Test/Build Signals

- `CONFIG_VIDEO_QCOM_CAMSS=y` or `m` should select the listed media helpers.
- `COMPILE_TEST` builds on non-Qualcomm architectures should compile CAMSS without unresolved dependency errors.
