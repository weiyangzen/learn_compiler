# Research: sources/linux/drivers/media/pci/ivtv/Kconfig

## Purpose
This Kconfig file defines build options for the ivtv PCI MPEG encoder/decoder driver, its ALSA PCM capture interface, and the cx23415 framebuffer support.

## Important APIs/Data Structures
Symbols are `VIDEO_IVTV`, `VIDEO_IVTV_ALSA`, `VIDEO_FB_IVTV`, and `VIDEO_FB_IVTV_FORCE_PAT`. `VIDEO_IVTV` selects tuner, EEPROM, cx2341x, decoder/encoder, audio, and helper subdevice drivers. `VIDEO_IVTV_ALSA` selects `SND_PCM`.

## Control Flow
Enabling `VIDEO_IVTV` builds the main V4L2 driver for cx23415/cx23416 cards. Enabling `VIDEO_IVTV_ALSA` adds a separate ALSA capture interface that uses the main driver's PCM stream. Enabling framebuffer support builds `ivtvfb` for cx23415 output hardware.

## Dependencies
The main driver depends on `VIDEO_DEV`, `PCI`, `I2C`, and `RC_CORE`. ALSA depends on the main driver and `SND`. Framebuffer depends on the main driver and `FB`, with a PAT override option limited to x86 PAT systems.

## Integration Points
The Makefile maps these symbols to `ivtv.o`, `ivtv-alsa.o`, and `ivtvfb.o`. The ALSA code in this work item is gated by `VIDEO_IVTV_ALSA`.

## Risks
The main option selects many analog TV subdevice drivers, so configuration changes can affect probe support for specific board designs. The PAT override explicitly trades framebuffer safety/performance behavior for forced initialization on PAT-enabled systems.

## Test/Build Signals
Build signals include expected module names `ivtv`, `ivtv-alsa`, and `ivtvfb` according to enabled symbols. Runtime signals include PCI card probe, V4L2 device creation, optional ALSA card registration, and optional framebuffer registration.
