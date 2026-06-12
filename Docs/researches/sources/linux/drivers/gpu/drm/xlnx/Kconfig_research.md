# Research: sources/linux/drivers/gpu/drm/xlnx/Kconfig

## Purpose
Defines configuration symbols for the Xilinx ZynqMP DisplayPort Subsystem DRM driver and optional DisplayPort audio support.

## Important APIs/Data Structures
`DRM_ZYNQMP_DPSUB` is the main tristate driver option. `DRM_ZYNQMP_DPSUB_AUDIO` is a bool that enables ASoC audio integration when the DRM driver is enabled.

## Control Flow
Kconfig controls whether the DisplayPort subsystem sources build and whether `zynqmp_dp_audio.o` is linked. Selecting the main symbol also selects DRM, bridge, GEM DMA, KMS, DP helper, generic PHY, DMA, and client setup helpers needed by the driver.

## Dependencies
The driver depends on `ARCH_ZYNQMP` or compile testing, common clocks, DRM, OF, DMA engine support, the ZynqMP PHY, and Xilinx DPDMA. Audio depends on SND and SND_SOC with module/builtin constraints.

## Integration Points
The symbols feed `drivers/gpu/drm/xlnx/Makefile`. They also align with runtime dependencies in the sources: clocks, PHY lanes, DPDMA channels, DRM bridge connector, GEM DMA buffers, and optional ASoC component registration.

## Risks
Misconfigured dependencies usually surface as build failures or probe deferral. Audio has stricter built-in/module constraints to avoid linking an audio component into an unavailable sound core.

## Test/Build Signals
`CONFIG_DRM_ZYNQMP_DPSUB=m/y` should build `zynqmp-dpsub.o`; enabling audio should add `zynqmp_dp_audio.o`. Runtime probe still depends on a valid device tree and hardware resources.
