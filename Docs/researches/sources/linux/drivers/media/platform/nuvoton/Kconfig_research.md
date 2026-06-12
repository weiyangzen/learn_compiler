# Research: sources/linux/drivers/media/platform/nuvoton/Kconfig

## Purpose
This Kconfig fragment exposes the Nuvoton NPCM Video Capture/Differentiation Engine and Encoding Compression Engine driver to the media platform menu.

## Important APIs/data structures
The single symbol is `VIDEO_NPCM_VCD_ECE`, a tristate option for the NPCM VCD/ECE V4L2 capture driver. It selects `VIDEOBUF2_DMA_CONTIG` and depends on platform media drivers, video-device support, and either `ARCH_NPCM` or `COMPILE_TEST`.

## Control flow
When enabled, Kbuild compiles the NPCM video driver through the sibling Makefile. The help text documents the two hardware roles: VCD captures/compares frames, and ECE compresses changed frame data into HEXTILE format.

## Dependencies
The symbol depends on `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, and architecture/compile-test availability. Runtime dependencies such as syscon regmaps, reset controls, and optional ECE phandles are handled by the C driver rather than Kconfig.

## Integration points
This option controls `npcm-video.o` and makes V4L2 capture support available for NPCM SoCs such as NPCM750 and NPCM845.

## Risks
Kconfig does not select V4L2 control/event helpers explicitly, relying on broader media dependencies. `COMPILE_TEST` can catch build errors but cannot validate NPCM-specific device-tree resources.

## Test/build signals
Build signal is successful compilation with `CONFIG_VIDEO_NPCM_VCD_ECE=m` or built-in. Runtime signal is probe of a `nuvoton,npcm750-vcd` or `nuvoton,npcm845-vcd` node and video-device registration.
