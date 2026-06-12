# Research: sources/linux/drivers/media/pci/solo6x10/Kconfig

## Purpose
This Kconfig entry exposes the Bluecherry/Softlogic 6x10 PCI capture-card driver as `CONFIG_VIDEO_SOLO6X10` and declares required media, audio, PCI, and I2C support.

## Important APIs/data structures
- `config VIDEO_SOLO6X10` is a tristate option named "Bluecherry / Softlogic 6x10 capture cards (MPEG-4/H.264)".
- Dependencies are `PCI`, `VIDEO_DEV`, `SND`, and `I2C`.
- Selected helpers include `BITREVERSE`, `FONT_SUPPORT`, `FONT_8x16`, `VIDEOBUF2_DMA_SG`, `VIDEOBUF2_DMA_CONTIG`, and `SND_PCM`.

## Control flow
There is no runtime flow. During kernel configuration, this symbol determines whether the Makefile builds `solo6x10.o`. The selected options support OSD font rendering, bit reversal, videobuf2 capture buffers, and PCM audio.

## Dependencies
The Kconfig entry coordinates with `sources/linux/drivers/media/pci/solo6x10/Makefile`. It enables dependencies needed by listed source files and by unlisted companion files such as V4L2, G.723 audio, P2M DMA, GPIO, TW28 decoder, and I2C support.

## Integration points
The help text identifies tested Bluecherry H.264 and MPEG-4 cards. The PCI ID table in `solo6x10-core.c` maps Softlogic and Bluecherry IDs to SOLO6010 or SOLO6110 variants.

## Risks
`FONT_8x16` is selected twice, which is harmless but redundant. Because audio `SND`/`SND_PCM` is required, video-only builds still pull sound dependencies. Missing companion driver pieces would manifest at link time because the Makefile builds a multi-object module.

## Test/build signals
Expected configuration signal is `CONFIG_VIDEO_SOLO6X10=m/y`. Build should compile all module objects and link `solo6x10.o`. Runtime validation requires PCI probe, V4L2 node creation, encoder node creation, and ALSA PCM initialization on supported cards.
