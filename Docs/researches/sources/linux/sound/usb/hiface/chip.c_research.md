# Research: sources/linux/sound/usb/hiface/chip.c

## Purpose
`chip.c` is the USB driver entry point for M2Tech hiFace compatible USB-SPDIF devices. It handles ALSA card creation, USB probe/disconnect, vendor ID matching, and delegation to the PCM engine.

## Important APIs/data structures
Important symbols include `hiface_chip_create()`, `hiface_chip_probe()`, `hiface_chip_disconnect()`, `device_table`, and `hiface_usb_driver`. `struct hiface_vendor_quirk` supplies a display name and an `extra_freq` flag. Module parameters `index`, `id`, and `enable` control ALSA card registration.

## Control flow
On probe, the driver sets interface 0 altsetting 0, finds an enabled card slot under `register_mutex`, creates an ALSA card, initializes PCM via `hiface_pcm_init()`, registers the card, and stores `hiface_chip` in interface data. Disconnect retrieves the chip, disconnects the card, aborts PCM streaming, and frees the card when closed.

## Dependencies
It depends on Linux USB driver registration, ALSA card APIs, module parameters, `chip.h`, and `pcm.h`.

## Integration points
`hiface_pcm_init()` builds the playback device. `hiface_pcm_abort()` handles disconnect shutdown. The USB ID table maps many vendor/product IDs to branded card names and optional high-rate support.

## Risks
Probe assumes the first interface can be set to altsetting 0. The card slot selection does not mark a slot consumed beyond ALSA registration state in this file. Incorrect `driver_info` casting would corrupt quirk interpretation.

## Test/build signals
Runtime signals include card creation/register errors, interface set failure, and correct card short/long names. Build signals include successful module USB table generation and linkage to PCM functions.
