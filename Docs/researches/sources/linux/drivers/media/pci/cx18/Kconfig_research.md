# Research: sources/linux/drivers/media/pci/cx18/Kconfig

## Purpose
Declares build options for the Conexant CX23418 V4L2 MPEG encoder driver and its optional ALSA DMA audio module.

## Important APIs/Data Structures
`config VIDEO_CX18` is the main tristate driver option. It depends on video, DVB core, PCI, I2C, and RC core, and selects tuner, EEPROM, CX2341X, CS5345, VB2 vmalloc, and optional demod/tuner subdrivers. `config VIDEO_CX18_ALSA` builds the separate ALSA module and depends on `VIDEO_CX18` plus `SND`, selecting `SND_PCM`.

## Control Flow
There is no runtime flow. Kconfig selection controls whether `cx18.o` and `cx18-alsa.o` are compiled.

## Dependencies
The dependencies mirror the code: PCI/I2C/V4L2 for the main card, DVB for digital support, RC core for remote control, and ALSA PCM for direct audio capture.

## Integration Points
This file connects the cx18 directory to the broader media Kconfig tree and enables the objects listed in the local Makefile.

## Risks
The ALSA module is separate and can be disabled even when the main cx18 driver is enabled, so code paths using `cx18_ext_init` must tolerate absence. Autoselected tuner/demod dependencies vary by `MEDIA_SUBDRV_AUTOSELECT`.

## Test/Build Signals
Build signals are successful compilation under `CONFIG_VIDEO_CX18` and optional `CONFIG_VIDEO_CX18_ALSA`. Config testing should cover main-only, ALSA-enabled, and subdriver-autoselect combinations.
