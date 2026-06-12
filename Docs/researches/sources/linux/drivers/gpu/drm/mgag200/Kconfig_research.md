# Research: sources/linux/drivers/gpu/drm/mgag200/Kconfig

## Purpose
This Kconfig file exposes the Matrox G200 DRM/KMS driver and a PREEMPT_RT-specific option to disable write-combined VRAM mappings. It defines when the driver can be selected and which DRM, I2C, and helper subsystems are pulled in.

## Important APIs/Data Structures
- `config DRM_MGAG200` is a tristate driver option for Matrox G200 desktop and server variants.
- `config DRM_MGAG200_DISABLE_WRITECOMBINE` is a boolean option gated by `DRM_MGAG200 && PREEMPT_RT`.
- Selected dependencies include `DRM_CLIENT_SELECTION`, `DRM_GEM_SHMEM_HELPER`, `DRM_KMS_HELPER`, `I2C`, and `I2C_ALGOBIT`.

## Control Flow
Kconfig has declarative dependency flow. Enabling `DRM_MGAG200` allows the Makefile to build `mgag200.o`; enabling the write-combine override changes `mgag200_device_preinit()` behavior through `CONFIG_DRM_MGAG200_DISABLE_WRITECOMBINE`.

## Dependencies
The driver depends on PCI and core DRM. It selects I2C algobit because `mgag200_ddc.c` implements DDC over DAC GPIO bits. The write-combine disable option depends on PREEMPT_RT because its purpose is real-time latency isolation.

## Integration Points
The build system consumes `CONFIG_DRM_MGAG200` in `mgag200/Makefile`. Runtime module loading also depends on the `modeset` module parameter handled in `mgag200_drv.c`.

## Risks
- Disabling write-combine can reduce framebuffer update performance, but leaving it enabled can disturb real-time workloads on affected servers.
- The driver selects I2C support unconditionally when enabled, which is required for DDC but increases the dependency surface.
- The help text mentions userspace compatibility expectations that are not enforced by Kconfig.

## Test/Build Signals
Build signals include `CONFIG_DRM_MGAG200=m/y` producing `mgag200.o` and successful builds with and without `CONFIG_DRM_MGAG200_DISABLE_WRITECOMBINE` under PREEMPT_RT.
