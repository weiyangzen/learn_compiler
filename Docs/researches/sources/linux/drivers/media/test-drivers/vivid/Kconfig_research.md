# Research: sources/linux/drivers/media/test-drivers/vivid/Kconfig

## Purpose
`Kconfig` declares the configuration options for the vivid virtual video test driver. It controls whether vivid is built, whether HDMI CEC emulation is included, whether framebuffer output-overlay testing is enabled, and the maximum number of vivid device instances.

## Important APIs/Data Structures
The main symbol is `VIDEO_VIVID`, a tristate virtual video driver depending on `VIDEO_DEV`, non-SPARC platforms, and DMA support. It selects font support, the 8x16 font, vmalloc and dma-contig videobuf2 backends, the V4L2 test pattern generator, and the media controller.

Optional symbols are `VIDEO_VIVID_CEC`, selecting `CEC_CORE`; `VIDEO_VIVID_OSD`, selecting framebuffer IOMEM helpers and defaulting enabled when valid; and `VIDEO_VIVID_MAX_DEVS`, an integer defaulting to 64.

## Control Flow
The Kconfig symbols feed the build system and conditional compilation. Enabling `VIDEO_VIVID` builds the vivid module. Enabling CEC adds `vivid-cec.o` in the Makefile and activates CEC fields and paths in core structures. Enabling OSD adds framebuffer overlay support.

## Dependencies
This file depends on broader kernel configuration symbols for V4L2, DMA, framebuffer core, CEC, fonts, videobuf2, TPG, and media controller support.

## Integration Points
`Makefile` consumes `CONFIG_VIDEO_VIVID`, `CONFIG_VIDEO_VIVID_CEC`, and `CONFIG_VIDEO_VIVID_OSD`. `vivid-core.h` uses `CONFIG_VIDEO_VIVID_MAX_DEVS` to define `VIVID_MAX_DEVS`. C source files use CEC and OSD config guards.

## Risks
The driver selects many media support features, so configuration changes affect build size and dependency closure. OSD has a special dependency allowing module/built-in combinations with framebuffer core; incorrect dependency changes can break link configurations.

## Test/Build Signals
Build validation includes `VIDEO_VIVID=m` and built-in configurations, with and without CEC/OSD. Runtime validation is module load producing configured virtual V4L2 device nodes and optional CEC/framebuffer features.
