# Research: sources/linux/drivers/media/pci/cx25821/Kconfig

## Purpose
Defines the kernel configuration switches for the Conexant cx25821 video driver and its optional ALSA DMA audio companion.

## Important APIs/data structures
- `config VIDEO_CX25821` is a tristate for the main V4L2 PCI driver.
- `config VIDEO_CX25821_ALSA` is a tristate for direct DMA audio support.
- The main driver depends on `VIDEO_DEV`, `PCI`, and `I2C`, and selects `I2C_ALGOBIT` and `VIDEOBUF2_DMA_SG`.
- The ALSA companion depends on `VIDEO_CX25821` and `SND`, and selects `SND_PCM`.

## Control flow
Kconfig has no runtime control flow. It controls whether the objects in the directory are compiled built-in, as modules, or not at all. Help text names the modules as `cx25821` and `cx25821-alsa`.

## Dependencies
Build-time dependencies are the media/V4L2 core, PCI, I2C, videobuf2 DMA scatter-gather support, and ALSA PCM for the audio option.

## Integration points
These symbols are consumed by the Makefile in the same directory to include `cx25821.o` and `cx25821-alsa.o`. They also express user-visible configuration choices in kernel configuration tools.

## Risks
The ALSA help text references function-01 PCI IDs that must align with the audio module's probing strategy. If dependencies are too broad or too narrow, configurations may build unusable modules or hide valid hardware support.

## Test/build signals
Expected build signals are successful compilation as `CONFIG_VIDEO_CX25821=m/y` and optional `CONFIG_VIDEO_CX25821_ALSA=m/y`, with the selected helper subsystems available.
