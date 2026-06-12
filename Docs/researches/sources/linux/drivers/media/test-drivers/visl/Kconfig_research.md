# Research: sources/linux/drivers/media/test-drivers/visl/Kconfig

## Purpose
`visl/Kconfig` declares configuration options for the Virtual Stateless Decoder Driver. It exposes the main `VIDEO_VISL` tristate and optional `VISL_DEBUGFS` support.

## Important APIs and Data Structures
`VIDEO_VISL` depends on `VIDEO_DEV` and selects `FONT_SUPPORT`, `FONT_8x16`, `VIDEOBUF2_VMALLOC`, `V4L2_MEM2MEM_DEV`, `MEDIA_CONTROLLER`, and `VIDEO_V4L2_TPG`. `VISL_DEBUGFS` is a bool depending on both `VIDEO_VISL` and `DEBUG_FS`.

## Control Flow
Enabling `VIDEO_VISL` causes the VISL Makefile to build the core virtual decoder objects. Enabling `VISL_DEBUGFS` adds debugfs-specific object code for bitstream dumping.

## Dependencies
The selected symbols match VISL's expected use of V4L2 mem2mem, media-controller registration, vmalloc-backed buffers, test pattern generation, and font-rendered output. Debugfs support additionally depends on kernel `DEBUG_FS`.

## Integration Points
This Kconfig file controls the VISL object list in `visl/Makefile` and presents the driver as a media test device for stateless decoder uAPI development.

## Risks
The driver is intended for uAPI development rather than real decode hardware behavior, so users should not treat it as a codec conformance oracle. `VISL_DEBUGFS` can expose bitstream buffers through debugfs and should be enabled only when that diagnostic surface is desired.

## Test and Build Signals
Build should verify `CONFIG_VIDEO_VISL=m/y` links `visl.o`, and `CONFIG_VISL_DEBUGFS=y` adds the debugfs object. Runtime signals include device registration, mem2mem queue operation, and optional debugfs files when enabled.
