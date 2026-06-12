# Research: sources/linux/drivers/media/platform/via/Kconfig

## Purpose
This Kconfig fragment exposes the VIA Chrome integrated camera controller driver as a selectable media platform driver.

## Important APIs/Data Structures
- `config VIDEO_VIA_CAMERA` defines the tristate option `"VIAFB camera controller support"`.
- Dependencies require `V4L_PLATFORM_DRIVERS`, `FB_VIA`, and `VIDEO_DEV`.
- The option selects `VIDEOBUF2_DMA_SG`.
- It conditionally selects `VIDEO_OV7670` when `VIDEO_CAMERA_SENSOR` is enabled.

## Control Flow
Kconfig has no runtime flow. During configuration, enabling `VIDEO_VIA_CAMERA` makes the build include the VIA camera object through the local Makefile and pulls required media buffer support into the configuration.

## Dependencies
The driver depends on the VIA framebuffer core and V4L2 video device infrastructure. The optional OV7670 selection matches the only sensor explicitly described by the help text and the C file.

## Integration Points
The matching Makefile builds `via-camera.o` when `CONFIG_VIDEO_VIA_CAMERA` is enabled. The help text identifies VIA Chrome9 chipsets and OLPC XO-1.5 systems with OV7670 sensors as the tested target.

## Risks
The Kconfig option is tied to `FB_VIA`, so the camera driver is not independently selectable without the framebuffer driver. The conditional sensor selection may still leave probe dependent on board wiring and I2C adapter availability. The help text notes limited testing scope.

## Test/Build Signals
Build signals are visible in generated configuration: `CONFIG_VIDEO_VIA_CAMERA=m` or `y` should build `via-camera.o` and select `VIDEOBUF2_DMA_SG`. Runtime testing requires a VIA Chrome9/OLPC-style platform with reserved framebuffer camera memory and an OV7670 sensor.
