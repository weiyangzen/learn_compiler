# Research: sources/linux/sound/usb/hiface/Makefile

## Purpose
This Makefile defines the build composition for the M2Tech hiFace compatible USB-SPDIF ALSA driver.

## Important APIs/data structures
It sets `snd-usb-hiface-y := chip.o pcm.o` and adds `snd-usb-hiface.o` to the build when `CONFIG_SND_USB_HIFACE` is enabled.

## Control flow
There is no runtime flow. Build flow links `chip.c` and `pcm.c` into one module object.

## Dependencies
The Makefile depends on the kernel Kbuild system and the `CONFIG_SND_USB_HIFACE` configuration symbol. The object files depend on ALSA core, USB core, and hiface local headers.

## Integration points
It integrates the hiface driver as a separate USB audio module, not as part of the generic `snd-usb-audio` object.

## Risks
If source files are renamed or new required files are added without updating this list, the module will fail to link or miss functionality. Configuration must expose `CONFIG_SND_USB_HIFACE` elsewhere.

## Test/build signals
The primary signal is whether `snd-usb-hiface.o` links with both `chip.o` and `pcm.o` under the enabled config. Missing symbols such as `hiface_pcm_init()` would indicate Makefile or source composition drift.
