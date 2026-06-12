# Research: sources/linux/drivers/media/platform/nuvoton/Makefile

## Purpose
This Makefile connects the NPCM media Kconfig symbol to the NPCM video driver object.

## Important APIs/data structures
`obj-$(CONFIG_VIDEO_NPCM_VCD_ECE) += npcm-video.o` is the only build rule. It produces the VCD/ECE V4L2 capture driver when the symbol is enabled.

## Control flow
Kbuild includes `npcm-video.o` in the directory build based on the tristate value of `VIDEO_NPCM_VCD_ECE`.

## Dependencies
The rule relies on Kconfig to supply required media and vb2 dependencies. The source file includes its own register header from the same directory.

## Integration points
This is the build link between the Nuvoton media platform menu and the implementation in `npcm-video.c`.

## Risks
There is no object grouping, so any future split into helper files would need Makefile updates. As written, the module name follows the object name `npcm-video`.

## Test/build signals
The expected signal is successful compilation/linking of `npcm-video.o` as built-in or module under `CONFIG_VIDEO_NPCM_VCD_ECE`.
